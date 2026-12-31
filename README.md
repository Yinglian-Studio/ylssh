> [View the English documentation here](./README.en.md)

# YLSSH

YLSSH For Yinglian Studio. © Yinglian Studio 2026.

联系邮箱：yinglianstudio@gmail.com　｜　版本：1.2.0

一个兼容 OpenSSH 协议的 SSH 客户端，面向手机与嵌入式 Linux（ARM64 / ARMv7 / x86-64）。

静态链接，无运行时依赖。传输协议、认证方式、主机指纹全部遵循 OpenSSH 的标准行为，可与 OpenSSH、Dropbear 以及手机上的 sshd 互通。

> **非标准 Linux 环境**（安卓上的前缀终端、根文件系统只读的容器等）：请使用
> `ylssh-prefix_1.2.0_aarch64.deb` / `ylssh-prefix_1.2.0_arm.deb`；
> 若 dpkg 不可用，改用 `install-prefix.sh` 或独立二进制。
> 装不上、连不通，请在评论区贴上完整报错。

---

## 目录

- [命令与选项](#命令与选项)
- [内置页面](#内置页面)
- [协议与算法兼容](#协议与算法兼容)
- [认证](#认证)
- [主机密钥与指纹](#主机密钥与指纹)
- [文件存放](#文件存放)
- [运行时的提示信息](#运行时的提示信息)
- [安装包一览](#安装包一览)
- [安装](#安装)
- [常见问题](#常见问题)
- [产物清单](#产物清单)
- [从源码构建](#从源码构建)
- [已知限制](#已知限制)

---

## 命令与选项

| 命令 | 作用 |
|---|---|
| `ylssh` | 无参运行，显示帮助页 |
| `ylssh -help` | 显示帮助页，与无参运行逐字节一致 |
| `ylssh -about` | 显示关于页 |
| `ylssh -connection <地址> [端口]` | 连接目标，端口默认 22 |
| `ylssh -c <地址> [端口]` | `-connection` 的简短形式，行为完全相同 |

选项别名（与上文等价，未列在帮助页里，但可用）：

| 别名 | 等价于 |
|---|---|
| `-h`、`--help` | `-help` |
| `--about` | `-about` |
| `--connection` | `-connection` |
| `-c=<地址>`、`-connection=<地址>` | `-c <地址>`（端口仍可跟在后面作为独立参数） |

示例：

```sh
ylssh -c 192.168.1.10                # 默认 22 端口
ylssh -c 192.168.1.10 2222           # 指定端口
ylssh -connection phone.lan 2222
ylssh -c=phone.lan 2222              # 等号写法
ylssh -c 2001:db8::10 22             # IPv6 地址直接写
ylssh -c root@192.168.1.10 22        # user@host 指定登录用户
```

- 地址支持 `user@host` 形式；不写用户时取本地登录名（`$USER`）。
- 端口会被校验：非数字或超出 1–65535 时报错退出，不会带着坏端口去连。
- 建立连接的超时是 30 秒。

---

## 内置页面

**帮助页**为 man 手册风格，全英文，段序如下：

```text
NAME / SYNOPSIS / DESCRIPTION / COMMANDS / OPTIONS / EXAMPLES /
FILES / ENVIRONMENT / AUTHENTICATION / EXIT STATUS / COMPATIBILITY /
AUTHORS / SEE ALSO
```

页脚：

```text
YLSSH 1.2.0                 Yinglian Studio                 YLSSH(1)
```

**关于页**固定三行输出：

```text
About
YLSSH For Yinglian Studio.
© Yinglian Studio 2026.
```

---

## 协议与算法兼容

- 传输协议为标准 SSH-2，客户端标识串为 `SSH-2.0-YLSSH_1.2.0`。
- 算法清单按 OpenSSH `myproposal.h` 的顺序排列，只保留 Go 传输层（RFC 4253）实际实现了的部分。
- 连接分两档，默认先用现代档：

| 档位 | 密钥交换 | 加密 | 完整性 | 主机密钥 |
|---|---|---|---|---|
| 现代（默认） | `mlkem768x25519-sha256`、`curve25519-sha256`（含 `@libssh.org`）、`ecdh-nistp256/384/521`、`dh-group-exchange-sha256`、`group16-sha512`、`group14-sha256` | `chacha20-poly1305@openssh.com`、`aes128/256-gcm@openssh.com`、`aes128/192/256-ctr` | `hmac-sha2-256/512`（含 `-etm`）、`hmac-sha1` | `ssh-ed25519`、`ecdsa-nistp256/384/521`、`rsa-sha2-512/256`、`ssh-rsa` |
| 老算法（自动降级） | 追加 `group14-sha1`、`group-exchange-sha1`、`group1-sha1` | 追加 `aes128-cbc`、`3des-cbc`、`arcfour` 系列 | 追加 `hmac-sha1-96` | 追加 `ssh-dss` |

- 首次握手若因“无共同算法”失败，会自动改用老算法清单重试一次，并在 stderr 打印
  `Warning: no common algorithm with default settings; retrying with legacy algorithms`。
- 设 `YLSSH_LEGACY=1` 可跳过现代档，直接使用老算法清单（不打印上述警告）。
- 服务端设置了登录 Banner 时，其文本会原样输出到 stderr。

已验证的场景：

| 场景 | 结果 |
|---|---|
| OpenSSH 10.2 默认配置（ARM64 服务器，非标准端口） | 一次握手成功，公钥认证通过 |
| 仅支持 `group14-sha1` + `aes128-cbc` + `hmac-sha1` + `ssh-rsa` 的老服务器 | 自动降级后成功，并用 RSA/SHA-1 完成签名认证 |
| `YLSSH_LEGACY=1` 直连现代服务器 | 成功 |
| 主机指纹未知 / 已确认 / 已变更三种状态 | 分别触发询问 / 静默通过 / MITM 告警中断 |
| `HashKnownHosts` 生成的哈希条目（`\|1\|salt\|hash`） | 正确匹配，无需重新确认 |

---

## 认证

尝试顺序固定，前面的成功就不再往后走：

1. **SSH agent**：读 `SSH_AUTH_SOCK`，使用 agent 里的密钥（`ssh-add` 加进去的）。
2. **私钥**：扫描 `~/.ssh/` 下 `id_ed25519`、`id_ecdsa`、`id_rsa`，再扫描该目录内其他 `id_*` 文件，最多加载 8 把。
3. **密码认证**：提示 `user@host's password: `，输入不回显，最多 3 次。
4. **键盘交互认证**（keyboard-interactive）：服务端发来的题目原样打印；不回显的题目走密码提示。

要点：

- 私钥文件名必须以 `id_` 开头才会被加载，`xxx_key` 这类不会被识别。
- 带密码短语的私钥**无法**使用——加载阶段不会弹出输入，会被静默跳过。解决办法是先 `ssh-add` 进 agent，或生成一份无短语副本。
- 没有 `-i` 这类指定私钥的参数，也没有配置文件；私钥位置由 `$HOME` 决定，`HOME` 不对就会找不到密钥。
- 有 agent 时优先用 agent，哪怕 `~/.ssh` 里也有同名密钥。

---

## 主机密钥与指纹

指纹为 `SHA256:` 加不带填充的 base64，与 `ssh-keygen -lf` 输出一致。

| 状态 | 行为 |
|---|---|
| 库中已有该主机且匹配 | 静默通过 |
| 库中无该主机（含无该密钥类型的条目） | 交互询问，答 `yes` 后写入并继续 |
| 库中有条目但密钥不同 | 打印 OpenSSH 同款 MITM 横幅，中断，退出码 255 |

未知主机的提示：

```text
The authenticity of host '[192.168.1.10]:2222' can't be established.
ssh-ed25519 key fingerprint is SHA256:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx.
Are you sure you want to continue connecting (yes/no)?
```

- 答 `yes` / `y` → 写入库，打印 `Warning: Permanently added '[host]:port' (keytype) to the list of known hosts.`
- 答 `no` / `n` / 空回车 / EOF → `Host key verification failed.`
- 端口 22 时提示里只显示主机名，非 22 端口显示 `[host]:port`，与 OpenSSH 一致。

指纹变更时的横幅包含 `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!`、`IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!` 等 OpenSSH 原文，最后是 `Host key verification failed.`。此时不会给出覆盖选项，需要手动处理：

```sh
# 删掉该主机所有条目（含哈希条目），或直接删整个库
sed -i '/example.com/d' ./.ylssh/host_key
```

库文件使用 OpenSSH 原生格式，支持 `HashKnownHosts` 生成的 `|1|salt|hmac-sha1` 哈希条目，可直接与 `ssh` 共用同一份文件的写法（复制过来即可读）。

---

## 文件存放

所有由本程序写入的内容都集中在**当前工作目录**下的 `.ylssh`：

```text
.ylssh/
├── file/        通用文件目录，首次运行时自动创建        (权限 700)
└── host_key     已连接过主机的主机密钥，OpenSSH 原生格式  (权限 600)
```

- `.ylssh` 目录本身权限 700；`file/` 与 `host_key` 首次连接时自动创建。
- 库位置与工作目录绑定：在 `~` 下连过某台机器，改到 `/tmp` 再连会重新询问指纹。
- 想固定位置，设环境变量：

```sh
export YLSSH_HOME=$HOME/.ylssh     # 之后无论在哪运行都用这一份库
```

- 无法创建目录时只打印 `Warning: cannot create <path>: <原因>`，连接照常进行，只是不落盘。

---

## 运行时的提示信息

| 阶段 | 文案 |
|---|---|
| 参数错误 | `ylssh: unknown option "-x"` + `Try 'ylssh -help' for more information.` |
| 缺地址 | `ylssh: no destination specified` + 同上 |
| 端口非法 | `ylssh: invalid port "abc": port must be a number between 1 and 65535` |
| 存储不可写 | `Warning: cannot create /path/.ylssh: permission denied` |
| 算法降级 | `Warning: no common algorithm with default settings; retrying with legacy algorithms` |
| 主机未知 | 见上文三行询问 |
| 主机指纹变更 | MITM 横幅 + `Host key verification failed.` |
| 密码提示 | `root@host's password: ` |
| 认证失败 | `ylssh: connect to host H port P: ssh: handshake failed: ssh: unable to authenticate, attempted methods [none password], no supported methods remain` |
| 会话建立失败 | `ylssh: unable to open session: ...` / `request pty failed: ...` / `failed to start remote shell: ...` |
| 连接结束 | `Connection to H:P closed.` |

退出码：正常结束为远端 shell 的状态（远端 `exit N` 即返回 N）；远端未返回退出状态时按 0 处理；任何本地错误为 `255`。

`attempted methods` 列表可以判断问题在哪：出现 `publickey` 说明密钥被加载但被拒（服务端没配这把公钥）；只有 `none password` 说明一把密钥都没读到。

---

## 安装包一览

`Architecture` 字段就是 dpkg 严格比较的那个字符串。同一个二进制给了两个架构名，装哪个取决于目标系统 `dpkg --print-architecture` 的输出。

**标准 Linux（文件装到 `/usr`）**

| 包 | Architecture | 适用 |
|---|---|---|
| `ylssh_1.2.0_arm64.deb` | `arm64` | Debian/Ubuntu ARM64，dpkg 报 `arm64` |
| `ylssh_1.2.0_armhf.deb` | `armhf` | 32 位 ARM（ARMv7），dpkg 报 `armhf` |
| `ylssh_1.2.0_aarch64.deb` | `aarch64` | 同样 ARM64，但系统 dpkg 报 `aarch64` |
| `ylssh_1.2.0_arm.deb` | `arm` | 同样 32 位 ARM，但系统 dpkg 报 `arm` |
| `ylssh_1.2.0_amd64.deb` | `amd64` | x86-64 |

**前缀环境（文件装到 `$PREFIX`，不改动根文件系统；包名 `ylssh-prefix`）**

| 包 | Architecture | 适用 |
|---|---|---|
| `ylssh-prefix_1.2.0_aarch64.deb` | `aarch64` | 64 位 Termux、userLAnd 等前缀环境 |
| `ylssh-prefix_1.2.0_arm.deb` | `arm` | 32 位前缀环境 |

说明：

- `aarch64` / `arm` 标准包与 `arm64` / `armhf` 包的二进制逐字节相同，仅 `control` 里的 Architecture 字符串不同。
- 前缀包安装路径为 `data/data/com.termux/files/usr/bin/ylssh`，命令名仍是 `ylssh`，并声明 `Provides: ylssh`。
- 两个前缀包与标准包的**包名不同**（`ylssh-prefix` 与 `ylssh`），可共存但会争同一个 `ylssh` 命令，建议只留一个。

---

## 安装

### 标准 Debian / Ubuntu / Mobian / postmarketOS

```sh
sudo dpkg -i ylssh_1.2.0_arm64.deb     # 或 _aarch64 / _armhf / _arm / _amd64
sudo apt-get -f install                # 若提示依赖问题
ylssh -help                            # 验证
```

安装内容：`/usr/bin/ylssh`、`/usr/share/man/man1/ylssh.1.gz`、`/usr/share/doc/ylssh/copyright`。

### Termux / 前缀环境（有 dpkg）

```sh
pkg install dpkg
dpkg -i ylssh-prefix_1.2.0_aarch64.deb
ylssh -help
```

### Termux / 前缀环境（无 dpkg 或想手动放）

```sh
chmod +x install-prefix.sh
sh install-prefix.sh                  # 自动识别架构，装到 $PREFIX/bin/ylssh
sh install-prefix.sh path/to/ylssh-1.2.0-linux-arm64   # 手动指定二进制
```

### 直接使用独立二进制（任何环境）

```sh
chmod +x ylssh-1.2.0-linux-arm64
./ylssh-1.2.0-linux-arm64 -c 192.168.1.10
```

需要放进 PATH 就 `install -m755 ylssh-1.2.0-linux-arm64 /usr/local/bin/ylssh`（或 `$PREFIX/bin`）。

### Termux 里的 proot Debian（proot-distro）

那是真正的 Debian 环境，`/` 可写，直接用标准包：

```sh
proot-distro login debian
# 容器内：
dpkg -i ylssh_1.2.0_arm64.deb        # 容器内 dpkg 报 arm64
```

### 卸载

```sh
sudo dpkg -r ylssh            # 标准包
dpkg -r ylssh-prefix          # 前缀包
```

`.ylssh` 是运行时数据，不在包内，卸载不会删除。

---

## 常见问题

**`package architecture (arm64) does not match system (aarch64)`**
系统把架构报成 `aarch64`。ARM64 机器请改装 `ylssh_1.2.0_aarch64.deb`；若系统同时根目录只读，用 `ylssh-prefix_1.2.0_aarch64.deb`。

**`error creating directory './usr': Read-only file system`**
装的是标准包（要写 `/usr`），但当前环境的根只读。改用前缀包或 `install-prefix.sh`。失败可能留下半装状态，先 `dpkg --remove --force-remove-reinstreq ylssh` 再装。

**`dial tcp: lookup host on [::1]:53: read: connection refused`**
DNS 配置指向本机 `::1:53` 但没有解析服务。改用 IP 直连、改 `resolv.conf`，或往 hosts 里加一行映射。

**`attempted methods [none password]`**
一把私钥都没加载到。检查 `$HOME/.ssh` 下是否有 `id_*` 文件、文件名前缀对不对、私钥是否带密码短语（带短语的会被跳过，用 `ssh-add` 或解密副本）。

**`attempted methods [none publickey password]`**
密钥加载了但被服务端拒绝。服务端 `authorized_keys` 里没有对应公钥，或公私钥不配对。

**连上后立刻 `Connection to H:P closed.`**
服务端拒绝分配 PTY 或拒绝启动 shell（如 sshd 的 `PermitTTY no`、账户 shell 被禁）。退出码 255。

---

## 产物清单

```text
dist/
├── ylssh_1.2.0_arm64.deb              1.3 MB  ARM64 标准环境（推荐）
├── ylssh_1.2.0_armhf.deb              1.4 MB  32 位 ARM 标准环境
├── ylssh_1.2.0_aarch64.deb            1.3 MB  ARM64，系统报 aarch64
├── ylssh_1.2.0_arm.deb                1.4 MB  32 位 ARM，系统报 arm
├── ylssh_1.2.0_amd64.deb              1.5 MB  x86-64
├── ylssh-prefix_1.2.0_aarch64.deb     1.3 MB  前缀环境 64 位
├── ylssh-prefix_1.2.0_arm.deb         1.4 MB  前缀环境 32 位
├── ylssh-1.2.0-linux-arm64            4.1 MB  免安装二进制
├── ylssh-1.2.0-linux-armhf            4.4 MB
├── ylssh-1.2.0-linux-amd64            4.4 MB
├── install-prefix.sh                          前缀环境安装脚本
├── build.sh                                   标准包与二进制构建脚本
├── build-prefix-deb.sh                        前缀包构建脚本
├── README.md                                  本文档
└── README.en.md                               英文文档
```

整包归档建议命名：`ylssh-1.2.0-linux-multiarch.zip`，内部顶层目录同名。

---

## 从源码构建

依赖：Go 1.26 或更新（`golang.org/x/crypto`、`x/term`、`x/sys`）。二进制为 `CGO_ENABLED=0` 静态链接。

```sh
sh build.sh              # 5 个标准包 + 3 个独立二进制
sh build-prefix-deb.sh   # 2 个前缀包
```

包内文件名、control 字段、BuildID 由脚本统一生成；版本号需同步修改三处：
`main.go` 的 `version`、`ylssh.1` 的 `.TH`、两个构建脚本的 `VERSION`。

编译参数：

```sh
CGO_ENABLED=0 go build -trimpath -buildvcs=false \
  -ldflags "-s -w -X main.version=1.2.0" -o ylssh .
```

---

## 已知限制

- 交互式 shell 是唯一会话形态：不能像 `ssh host command` 那样直接执行单条远端命令，也没有 `-t` / `-T` 开关。
- 没有端口转发（`-L` / `-R` / `-D`）、没有 `-J` 跳板、没有 scp/sftp。
- 没有配置文件，没有 `-i` 指定私钥，没有 `-o` 设置选项；私钥只能放 `~/.ssh/id_*`，行为只能靠 `YLSSH_LEGACY`、`YLSSH_HOME`、`SSH_AUTH_SOCK` 调节。
- 不支持带密码短语的私钥（不弹短语输入）。
- 主机密钥库只增不删，没有 `-R` 之类的删除命令，需手改 `host_key` 文件。
- 远端 locale、`TERM` 由服务端决定，本端不传递额外环境变量。
- 移动端网络切换（Wi-Fi ↔ 蜂窝）后旧连接不会自动重连。
- ARM64 / ARMv7 包在真机上未做全量回归，安装与连接验证主要在 x86-64 上完成；如遇问题请反馈具体机型与报错。

---

YLSSH For Yinglian Studio. © Yinglian Studio 2026.

> 感谢你们的反馈和 PR！