# Ask:

我如果在container里面用宿主机的gpg命令，可以有什么方案？
key也在宿主机


# Answer:

可以，但分成几种路子，差别很大。

最直接的结论：

**最推荐的方案**
是：

**容器里用自己的 `gpg`，把宿主机的 `gpg-agent` socket 挂进去，私钥仍只放在宿主机。**

而不是硬把宿主机的 `/usr/bin/gpg` 拿到容器里跑。后者能搞，但很脆，很丑，也容易踩 ABI / 依赖 / 权限坑。

---

## 方案 1：容器里装 `gpg`，挂宿主机的 keyring

这是最简单的。

做法就是把宿主机的 `~/.gnupg` 挂到容器里：

```bash
docker run --rm -it \
  -v $HOME/.gnupg:/root/.gnupg \
  your-image bash
```

然后容器里自己装 `gpg`，直接用。

### 优点

* 最省事
* 基本不用折腾 socket

### 缺点

* **私钥实际上已经对容器可见了**
* 容器里一旦被拿下，等于宿主机 key 也暴露
* `trustdb`、权限、ownertrust 之类会互相影响

### 适合

* 本地临时开发
* 你对容器完全信任
* 只是想快点跑通

---

## 方案 2：容器里装 `gpg`，只挂宿主机的 `gpg-agent` socket

这是一般最合理的。

思路是：

* 私钥仍在宿主机 `~/.gnupg/private-keys-v1.d`
* `gpg-agent` 也跑在宿主机
* 容器里只有 `gpg`
* 容器通过 socket 去请求 agent 做签名/解密

这样容器不直接碰私钥文件。

### 大概结构

宿主机先确认 agent socket 路径：

```bash
gpgconf --list-dirs agent-socket
```

常见会是类似：

```bash
/run/user/1000/gnupg/S.gpg-agent
```

然后启动容器时把这个 socket 挂进去。比如容器里也用同一路径：

```bash
docker run --rm -it \
  -v /run/user/1000/gnupg:/run/user/1000/gnupg \
  -e XDG_RUNTIME_DIR=/run/user/1000 \
  your-image bash
```

容器里再装 `gpg`。

有时还需要让容器内用户 UID 跟宿主机一致，不然 socket 权限过不去：

```bash
docker run --rm -it \
  --user 1000:1000 \
  -v /run/user/1000/gnupg:/run/user/1000/gnupg \
  -e XDG_RUNTIME_DIR=/run/user/1000 \
  your-image bash
```

### 这套的关键点

容器里 `gpg` 要能找到 agent。最稳妥的是让容器里的环境和路径尽量跟宿主机一致。

有些场景下你还会需要一个容器内自己的 `GNUPGHOME`，只保存公钥和配置，不保存私钥：

```bash
export GNUPGHOME=/work/gnupg
mkdir -p "$GNUPGHOME"
chmod 700 "$GNUPGHOME"
```

公钥可以单独 import。

### 优点

* 私钥不直接暴露给容器文件系统
* 安全性明显比直接挂整个 `~/.gnupg` 好
* 适合签名场景

### 缺点

* 要处理 socket 权限、UID、`pinentry`、TTY
* 比方案 1 麻烦一点

### 适合

* CI/CD
* 容器只需要签名
* 你想让 key “仍属于宿主机”

---

## 方案 3：容器里根本不碰 GPG，直接调用宿主机做签名

这个其实最干净。

比如：

* 容器通过 `ssh host gpg ...`
* 或者宿主机提供一个很薄的签名脚本 / API / Unix socket 服务
* 容器把待签名内容发给宿主机，宿主机返回签名结果

### 例子

容器里执行：

```bash
ssh yourhost 'gpg --detach-sign --armor -u YOURKEYID -o - /tmp/input'
```

或者更实在一点，宿主机准备个 wrapper：

```bash
#!/bin/sh
gpg --batch --yes --detach-sign --armor -u YOURKEYID "$@"
```

容器只调用这个 wrapper。

### 优点

* 隔离最好
* 容器里完全不需要 keyring
* 不会碰到 container 内 `gpg` / `agent` 路径兼容问题

### 缺点

* 交互链路变长
* 要处理 ssh 权限 / 主机信任 / 文件传递

### 适合

* 生产环境
* 对 key 安全要求高
* 你不想让容器碰任何 key 材料

---

## 方案 4：把宿主机的 `/usr/bin/gpg` 直接挂到容器里用

**能做，但通常不推荐。**

理论上你可以：

```bash
-v /usr/bin/gpg:/usr/bin/gpg:ro
-v /lib/x86_64-linux-gnu:/lib/x86_64-linux-gnu:ro
-v /usr/lib/x86_64-linux-gnu:/usr/lib/x86_64-linux-gnu:ro
```

再把宿主机 `~/.gnupg` 或 agent socket 一起挂进去。

但问题很多：

* 宿主机和容器的 libc / libgcrypt / libassuan / libreadline 版本可能不配
* 容器镜像发行版不同会炸
* 动态链接库一长串
* 很难维护
* 你本来是为了隔离，结果把宿主机运行时环境半个都拖进来了

所以这条路一般只在**极端兼容性要求**下临时救火，不作为正经方案。

---

## 如果你的核心要求是“key 一定留在宿主机”

那优先级大概是这样：

### 最佳实践

**方案 3 > 方案 2 > 方案 1 > 方案 4**

也就是：

1. **宿主机代签**
2. **宿主机 `gpg-agent` socket 转发到容器**
3. **直接挂整个 `~/.gnupg`**
4. **直接拿宿主机 `gpg` 二进制进容器跑**

---

## 你大概率会踩的坑

### 1. socket 权限

宿主机 agent socket 通常只允许同 UID 访问。
所以容器里最好：

* `--user 宿主机UID:宿主机GID`
* 或者做用户映射

### 2. pinentry / 口令输入

如果私钥有 passphrase，签名时 agent 可能要弹 pinentry。

这时问题是：

* pinentry 在宿主机弹，还是容器里弹？
* 容器有没有 TTY？
* CI 里根本没法交互

CI 场景通常要么：

* 预先解锁 agent
* 要么用 loopback pinentry
* 要么改成宿主机 wrapper 统一处理

### 3. `GNUPGHOME` 混用

不要让容器和宿主机同时乱改同一个 `~/.gnupg`，容易把权限、trustdb 搞乱。

### 4. root 容器

你宿主机 key 在普通用户目录下，但容器里用 root 去读，权限和路径会很别扭。
通常**让容器内用户和宿主机用户 UID 对齐**会顺很多。

---

## 实战上我会怎么选

### 本地开发，图省事

挂 `~/.gnupg`，但只在你完全信任的容器里这么干。

### 想保住私钥边界

挂 `gpg-agent` socket，容器里自己装 `gpg`。

### 生产 / CI / 合规要求高

不要让容器直接碰 key。
让宿主机代签，或者干脆上 KMS / HSM / Vault / cosign keyless 这一类更现代的方案。

---

## 一句话总结

你要的是“在 container 里触发，但 key 还在宿主机”。

那最像样的做法不是“container 直接用宿主机的 gpg 可执行文件”，而是：

**container 用自己的 gpg，真正签名能力通过宿主机的 `gpg-agent` 或宿主机 wrapper 提供。**

如果你愿意，我下一条可以直接给你一版：

* **Docker 示例**
* **Podman 示例**
* **CI/CD 示例**
* **“只签名不暴露私钥”的最小可用骨架**


# Ask:
实际上的使用场景是，
我有加密的文件，需要在springbatch里面去读他。
然后我在springbatch里面用processbuilder调用gpg。
尽量不发生要把key拿到容器的操作，这样很麻烦。

在这个背景下你再想想看

# Answer:
在你这个背景下，我会把结论改得更明确一点：

**最合适的不是“容器里用宿主机的 gpg 二进制”，而是：**
**容器里有自己的 `gpg` 客户端，私钥和 `gpg-agent` 留在宿主机，容器只挂宿主机的 agent socket。**

因为 GnuPG 官方对 `gpg-agent --extra-socket` 的定义，本来就是让([gnupg.org][1])nt，用本机私钥做解密/签名，但不把私钥暴露给远端”。官方还说明，从这个 `extra-socket` 进来的连接会按“remote origin”的受限模式处理。([gnupg.org][1])这个场景里，优先级我会排成这样：

**1. 容器内 `gpg` + 宿主机 `gpg-agent` socket**
**2. 宿主机先解密，Spring Batch 读明文临时文件/管道**
**3. 直接把 key 或整个 `~/.gnupg` 搬进容器**
**4. 直接把宿主机 `/usr/bin/gpg` 挂进容器**

第四种我现在基本不建议了。你真正要复用的不是宿主机那个二进制，而是**宿主机上的“私钥能力”**。

你这个 Spring Batch 场景里，程序结构我也会顺手改一下：

**不要每条记录调一次 `gpg`。**
应该按“**每个输入文件只启动一次 `gpg` 进程**”来设计。

更实用的两种落地法：

**法 A：流式解密，不落明文文件**

* Spring Batch 在 step 开头用 `ProcessBuilder` 启一次
  `gpg --batch --decrypt --output - /path/in/file.csv.gpg`
* 你的 reader 直接读这个进程的 `stdout`
* 这样明文不落盘，最干净

**法 B：前置 step 解到临时文件，再用现成 reader 读**

* 先用一个 tasklet 把 `.gpg` 解到 job 临时目录
* 后面继续用你熟悉的 `FlatFileItemReader`
* step 结束就删临时文件

如果你现在的 Batch 已经强依赖“给我一个文件路径”，那 **法 B 通常改动最小**。如果你更在意不落盘，才上 **法 A**。

还有一个关键点：
你真正麻烦的，往往不是“私钥文件在哪里”，而是**私钥口令怎么解锁**。

GnuPG 官方文档里，`gpg-agent` 支持口令缓存（有默认 TTL / 最大 TTL），也支持用 `gpg-preset-passphrase` 预先把口令塞进 agent 缓存，但前提是 agent 允许 `allow-preset-passphrase`。官方也支持 loopback pinentry，不过那要求 agent 允许 loopback，且本质上还是把口令交给调用方。([gnupg.org][1])你的目标，**最好不要让容器自己传口令**。更像样的做法是：

* 在宿主机上先把 key 解锁一次，让 agent 缓存住
* 或者只在宿主机上做 `gpg-preset-passphrase`
* 容器里只负责发起解密请求

这样容器里既没有私钥文件，也没有私钥口令。

你可以把它理解成：

* **容器**：只负责“我现在要解这个文件”
* **宿主机 agent**：真正持有并使用私钥
* **宿主机 pinentry / cache**：负责解锁

---

### 这事怎么接到 Docker / Spring Batch 里

宿主机先看 socket 路径：

```bash
gpgconf --list-dirs agent-extra-socket
```

然后启动容器时，只挂 **runtime socket 目录**，不要挂整个 `~/.gnupg`：

```bash
docker run --rm \
  --user $(id -u):$(id -g) \
  -e XDG_RUNTIME_DIR=/run/user/$(id -u) \
  -v /run/user/$(id -u)/gnupg:/run/user/$(id -u)/gnupg \
  your-batch-image
```

关键点只有两个：

* **容器内 UID 尽量和宿主机一致**，不然 socket 权限容易过不去
* **只挂 socket 所在的 runtime 目录**，不要顺手把私钥目录也挂进去

然后 Java 里：

```java
ProcessBuilder pb = new ProcessBuilder(
    "gpg",
    "--batch",
    "--decrypt",
    "--output", "-",
    "/data/in/input.csv.gpg"
);
pb.redirectErrorStream(true);
Process p = pb.start();
InputStream in = p.getInputStream();
```

后面你要么把 `in` 包成 reader，要么先写到临时文件。

---

### 我对你这个场景的最终建议

如果你问我“最像样、最省折腾、又不搬 key”的方案，我会选这个：

**宿主机维护 `gpg-agent` 和私钥**
**容器里只装 `gpg` 客户端**
**挂 agent socket**
**Spring Batch 对每个加密文件只起一次 `gpg --decrypt`**
**最好在 job 开始前由宿主机先把 key 解锁好**

这样基本满足你这几个目标：

* 不把 key 搬进容器
* 继续保留你现在 `ProcessBuilder` 调 `gpg` 的思路
* 改动量不大
* 不需要去折腾“容器直接跑宿主机的 gpg 可执行文件”这种脆弱方案

如果你愿意，我下一条直接给你一版 **Spring Batch 骨架**：
一个是“stdout 流式 reader 版”，一个是“前置 tasklet 解到临时文件版”。

[1]: https://www.gnupg.org/documentation/manuals/gnupg/Agent-Options.html "Agent Options (Using the GNU Privacy Guard)"
