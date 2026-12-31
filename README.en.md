> [查看中文文档](./README.md)

# YLSSH

YLSSH For Yinglian Studio. © Yinglian Studio 2026.

Contact: yinglianstudio@gmail.com &nbsp;|&nbsp; Version: 1.2.0

An OpenSSH-compatible SSH client for mobile devices and embedded Linux systems (ARM64, ARMv7, x86-64).

It is statically linked and has no runtime dependencies. The transport protocol, authentication methods and host key fingerprints follow standard OpenSSH behaviour, so it interoperates with OpenSSH, Dropbear and the sshd shipped on mobile devices.

> **Non-standard Linux environments** (prefixed terminal environments on Android, containers with a read-only root filesystem): use `ylssh-prefix_1.2.0_aarch64.deb` or `ylssh-prefix_1.2.0_arm.deb`. If dpkg is unavailable, use `install-prefix.sh` or a standalone binary. If installation or connection fails, please post the complete error message in the comments.

---

## Contents

- [Commands and options](#commands-and-options)
- [Built-in pages](#built-in-pages)
- [Protocol and algorithm compatibility](#protocol-and-algorithm-compatibility)
- [Authentication](#authentication)
- [Host keys and fingerprints](#host-keys-and-fingerprints)
- [File storage](#file-storage)
- [Runtime messages](#runtime-messages)
- [Packages](#packages)
- [Installation](#installation)
- [Troubleshooting](#troubleshooting)
- [Artifacts](#artifacts)
- [Building from source](#building-from-source)
- [Known limitations](#known-limitations)

---

## Commands and options

| Command | Description |
|---|---|
| `ylssh` | Run without arguments; shows the help page |
| `ylssh -help` | Shows the help page; byte-for-byte identical to running with no arguments |
| `ylssh -about` | Shows the about page |
| `ylssh -connection <address> [port]` | Connect to a host; the port defaults to 22 |
| `ylssh -c <address> [port]` | Short form of `-connection`, behaves identically |

Aliases (equivalent to the above; not listed in the help page but accepted):

| Alias | Equivalent to |
|---|---|
| `-h`, `--help` | `-help` |
| `--about` | `-about` |
| `--connection` | `-connection` |
| `-c=<address>`, `-connection=<address>` | `-c <address>` (the port may still follow as a separate argument) |

Examples:

```sh
ylssh -c 192.168.1.10                # default port 22
ylssh -c 192.168.1.10 2222           # explicit port
ylssh -connection phone.lan 2222
ylssh -c=phone.lan 2222              # equals form
ylssh -c 2001:db8::10 22             # IPv6 address
ylssh -c root@192.168.1.10 22        # user@host selects the login user
```

- The destination accepts the `user@host` form; when the user is omitted the local login name (`$USER`) is used.
- The port is validated: a non-numeric value or anything outside 1–65535 aborts with an error instead of being used.
- Establishing the connection has a 30 second timeout.

---

## Built-in pages

The **help page** is written in man-page style and is entirely in English, with the following sections:

```text
NAME / SYNOPSIS / DESCRIPTION / COMMANDS / OPTIONS / EXAMPLES /
FILES / ENVIRONMENT / AUTHENTICATION / EXIT STATUS / COMPATIBILITY /
AUTHORS / SEE ALSO
```

Footer:

```text
YLSSH 1.2.0                 Yinglian Studio                 YLSSH(1)
```

The **about page** always prints exactly three lines:

```text
About
YLSSH For Yinglian Studio.
© Yinglian Studio 2026.
```

---

## Protocol and algorithm compatibility

- The transport protocol is standard SSH-2; the client identification string is `SSH-2.0-YLSSH_1.2.0`.
- The algorithm lists follow the order of OpenSSH's `myproposal.h`, restricted to what the Go transport layer (RFC 4253) actually implements.
- Two tiers are used; the modern tier is tried first:

| Tier | Key exchange | Encryption | Integrity | Host keys |
|---|---|---|---|---|
| Modern (default) | `mlkem768x25519-sha256`, `curve25519-sha256` (incl. `@libssh.org`), `ecdh-nistp256/384/521`, `dh-group-exchange-sha256`, `group16-sha512`, `group14-sha256` | `chacha20-poly1305@openssh.com`, `aes128/256-gcm@openssh.com`, `aes128/192/256-ctr` | `hmac-sha2-256/512` (incl. `-etm`), `hmac-sha1` | `ssh-ed25519`, `ecdsa-nistp256/384/521`, `rsa-sha2-512/256`, `ssh-rsa` |
| Legacy (automatic fallback) | additionally `group14-sha1`, `group-exchange-sha1`, `group1-sha1` | additionally `aes128-cbc`, `3des-cbc`, `arcfour` family | additionally `hmac-sha1-96` | additionally `ssh-dss` |

- If the first handshake fails because no common algorithm exists, the legacy list is retried once automatically and `Warning: no common algorithm with default settings; retrying with legacy algorithms` is printed to stderr.
- Setting `YLSSH_LEGACY=1` skips the modern tier and uses the legacy list directly (without the warning).
- If the server sends a login banner, its text is passed through to stderr.

Verified scenarios:

| Scenario | Result |
|---|---|
| OpenSSH 10.2 with default settings (ARM64 server, non-standard port) | Handshake succeeds on the first attempt, public key authentication works |
| Old server supporting only `group14-sha1` + `aes128-cbc` + `hmac-sha1` + `ssh-rsa` | Succeeds after automatic fallback, including RSA/SHA-1 signature authentication |
| `YLSSH_LEGACY=1` against a modern server | Succeeds |
| Unknown / confirmed / changed host key states | Prompts / passes silently / aborts with the MITM banner |
| Hashed entries produced by `HashKnownHosts` (`\|1\|salt\|hash`) | Matched correctly, no re-confirmation needed |

---

## Authentication

Methods are attempted in a fixed order; the first success ends the process:

1. **SSH agent**: uses keys from `SSH_AUTH_SOCK` (whatever was added with `ssh-add`).
2. **Private keys**: scans `~/.ssh/` for `id_ed25519`, `id_ecdsa`, `id_rsa`, then any other `id_*` file in that directory, loading at most 8 keys.
3. **Password authentication**: prompts with `user@host's password: `, input is not echoed, up to 3 attempts.
4. **Keyboard-interactive**: the server's prompts are printed verbatim; non-echo prompts use the password prompt.

Notes:

- A private key is only loaded if its file name starts with `id_`; names such as `xxx_key` are ignored.
- **Passphrase-protected private keys do not work** — no passphrase prompt is issued during loading, the key is silently skipped. Add it to an agent with `ssh-add`, or keep an unencrypted copy.
- There is no `-i` option and no configuration file; the key location is derived from `$HOME`, so an unexpected `HOME` means no keys are found.
- Agent keys take precedence over keys in `~/.ssh`.

---

## Host keys and fingerprints

Fingerprints use `SHA256:` plus unpadded base64 and match the output of `ssh-keygen -lf`.

| State | Behaviour |
|---|---|
| Host present in the store and matching | Passes silently |
| Host absent (or no entry of that key type) | Interactive prompt; answering `yes` stores the key and continues |
| Entry exists but the key differs | OpenSSH-style MITM banner, connection aborted, exit status 255 |

Prompt for an unknown host:

```text
The authenticity of host '[192.168.1.10]:2222' can't be established.
ssh-ed25519 key fingerprint is SHA256:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx.
Are you sure you want to continue connecting (yes/no)?
```

- `yes` / `y` → the key is written and `Warning: Permanently added '[host]:port' (keytype) to the list of known hosts.` is printed.
- `no` / `n` / empty line / EOF → `Host key verification failed.`
- With port 22 the prompt shows only the host name; other ports show `[host]:port`, exactly like OpenSSH.

On a changed key the banner contains OpenSSH's original wording (`WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!`, `IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!`, …) and ends with `Host key verification failed.` No override option is offered; edit the store manually:

```sh
# Remove every entry for that host (hashed entries included), or delete the store
sed -i '/example.com/d' ./.ylssh/host_key
```

The store uses the native OpenSSH format and understands entries hashed by `HashKnownHosts` (`|1|salt|hmac-sha1`), so a file produced by `ssh` can be copied in and read directly.

---

## File storage

Everything YLSSH writes lives in `.ylssh` under the **current working directory**:

```text
.ylssh/
├── file/        general purpose directory, created on first run        (mode 700)
└── host_key     host keys of previously connected hosts, OpenSSH format (mode 600)
```

- `.ylssh` itself is mode 700; `file/` and `host_key` are created on the first connection.
- The store is tied to the working directory: connecting from `~` and then from `/tmp` prompts for the fingerprint twice.
- To pin the location:

```sh
export YLSSH_HOME=$HOME/.ylssh     # one single store regardless of the working directory
```

- If the directory cannot be created, only `Warning: cannot create <path>: <reason>` is printed; the connection still proceeds, it just is not recorded.

---

## Runtime messages

| Stage | Text |
|---|---|
| Bad argument | `ylssh: unknown option "-x"` + `Try 'ylssh -help' for more information.` |
| Missing destination | `ylssh: no destination specified` + the same hint |
| Invalid port | `ylssh: invalid port "abc": port must be a number between 1 and 65535` |
| Unwritable storage | `Warning: cannot create /path/.ylssh: permission denied` |
| Algorithm fallback | `Warning: no common algorithm with default settings; retrying with legacy algorithms` |
| Unknown host | the three-line prompt shown above |
| Changed host key | MITM banner + `Host key verification failed.` |
| Password prompt | `root@host's password: ` |
| Authentication failure | `ylssh: connect to host H port P: ssh: handshake failed: ssh: unable to authenticate, attempted methods [none password], no supported methods remain` |
| Session failure | `ylssh: unable to open session: ...` / `request pty failed: ...` / `failed to start remote shell: ...` |
| Connection end | `Connection to H:P closed.` |

Exit status: the remote shell's status on a normal exit (a remote `exit N` returns N); if the remote provides no exit status it counts as 0; any local error returns `255`.

The `attempted methods` list tells you where it broke: if `publickey` appears, keys were loaded but rejected (the server lacks the matching entry in `authorized_keys`); if only `none password` appears, no key was loaded at all.

---

## Packages

The `Architecture` field is exactly the string dpkg compares. The same binary is provided under two architecture names; pick the package that matches `dpkg --print-architecture` on the target system.

**Standard Linux (files installed under `/usr`)**

| Package | Architecture | Suitable for |
|---|---|---|
| `ylssh_1.2.0_arm64.deb` | `arm64` | Debian/Ubuntu ARM64 reporting `arm64` |
| `ylssh_1.2.0_armhf.deb` | `armhf` | 32-bit ARM (ARMv7) reporting `armhf` |
| `ylssh_1.2.0_aarch64.deb` | `aarch64` | Same ARM64, but the system reports `aarch64` |
| `ylssh_1.2.0_arm.deb` | `arm` | Same 32-bit ARM, but the system reports `arm` |
| `ylssh_1.2.0_amd64.deb` | `amd64` | x86-64 |

**Prefix environments (files installed under `$PREFIX`, root filesystem untouched; package name `ylssh-prefix`)**

| Package | Architecture | Suitable for |
|---|---|---|
| `ylssh-prefix_1.2.0_aarch64.deb` | `aarch64` | 64-bit Termux, userLAnd and similar prefix environments |
| `ylssh-prefix_1.2.0_arm.deb` | `arm` | 32-bit prefix environments |

Notes:

- The `aarch64` / `arm` standard packages contain binaries byte-for-byte identical to the `arm64` / `armhf` ones; only the `Architecture` string differs.
- Prefix packages install to `data/data/com.termux/files/usr/bin/ylssh`; the command is still `ylssh`, and the package declares `Provides: ylssh`.
- The prefix packages have a different **package name** (`ylssh-prefix` vs `ylssh`). They can coexist but compete for the same `ylssh` command, so keep only one.

---

## Installation

### Standard Debian / Ubuntu / Mobian / postmarketOS

```sh
sudo dpkg -i ylssh_1.2.0_arm64.deb     # or _aarch64 / _armhf / _arm / _amd64
sudo apt-get -f install                # if dependency errors appear
ylssh -help                            # verify
```

Installed files: `/usr/bin/ylssh`, `/usr/share/man/man1/ylssh.1.gz`, `/usr/share/doc/ylssh/copyright`.

### Termux / prefix environments (with dpkg)

```sh
pkg install dpkg
dpkg -i ylssh-prefix_1.2.0_aarch64.deb
ylssh -help
```

### Termux / prefix environments (no dpkg, or manual placement)

```sh
chmod +x install-prefix.sh
sh install-prefix.sh                  # auto-detects arch, installs to $PREFIX/bin/ylssh
sh install-prefix.sh path/to/ylssh-1.2.0-linux-arm64   # explicit binary
```

### Standalone binary (any environment)

```sh
chmod +x ylssh-1.2.0-linux-arm64
./ylssh-1.2.0-linux-arm64 -c 192.168.1.10
```

To put it on `PATH`: `install -m755 ylssh-1.2.0-linux-arm64 /usr/local/bin/ylssh` (or `$PREFIX/bin`).

### proot Debian inside Termux (proot-distro)

That is a real Debian environment with a writable root, so use the standard package:

```sh
proot-distro login debian
# inside the container:
dpkg -i ylssh_1.2.0_arm64.deb        # its dpkg reports arm64
```

### Uninstalling

```sh
sudo dpkg -r ylssh            # standard packages
dpkg -r ylssh-prefix          # prefix packages
```

`.ylssh` is runtime data and does not belong to the package, so uninstalling never removes it.

---

## Troubleshooting

**`package architecture (arm64) does not match system (aarch64)`**
The system reports `aarch64`. On ARM64 install `ylssh_1.2.0_aarch64.deb` instead; if the root filesystem is also read-only, use `ylssh-prefix_1.2.0_aarch64.deb`.

**`error creating directory './usr': Read-only file system`**
A standard package (which writes to `/usr`) was installed in an environment with a read-only root. Use a prefix package or `install-prefix.sh`. A failed attempt can leave a half-installed state; run `dpkg --remove --force-remove-reinstreq ylssh` first.

**`dial tcp: lookup host on [::1]:53: read: connection refused`**
Resolver configuration points at a local `::1:53` with no DNS service listening. Connect by IP, fix `resolv.conf`, or add a hosts entry.

**`attempted methods [none password]`**
No private key was loaded. Check that `$HOME/.ssh` contains an `id_*` file with the right prefix, and that the key is not passphrase-protected (those are skipped — use `ssh-add` or an unencrypted copy).

**`attempted methods [none publickey password]`**
Keys were loaded but rejected by the server: the matching public key is missing from `authorized_keys`, or the pair does not correspond.

**Immediate `Connection to H:P closed.` after connecting**
The server refused the PTY or the shell (for example `PermitTTY no`, or a disabled account shell). Exit status 255.

---

## Artifacts

```text
dist/
├── ylssh_1.2.0_arm64.deb              1.3 MB  ARM64 standard (recommended)
├── ylssh_1.2.0_armhf.deb              1.4 MB  32-bit ARM standard
├── ylssh_1.2.0_aarch64.deb            1.3 MB  ARM64 for systems reporting aarch64
├── ylssh_1.2.0_arm.deb                1.4 MB  32-bit ARM for systems reporting arm
├── ylssh_1.2.0_amd64.deb              1.5 MB  x86-64
├── ylssh-prefix_1.2.0_aarch64.deb     1.3 MB  64-bit prefix environments
├── ylssh-prefix_1.2.0_arm.deb         1.4 MB  32-bit prefix environments
├── ylssh-1.2.0-linux-arm64            4.1 MB  standalone binary
├── ylssh-1.2.0-linux-armhf            4.4 MB
├── ylssh-1.2.0-linux-amd64            4.4 MB
├── install-prefix.sh                          prefix environment installer
├── build.sh                                   standard packages and binaries
├── build-prefix-deb.sh                        prefix packages
├── README.md                                  Chinese documentation
└── README.en.md                               this document
```

Suggested archive name: `ylssh-1.2.0-linux-multiarch.zip`, with a top-level directory of the same name.

---

## Building from source

Requirements: Go 1.26 or newer (`golang.org/x/crypto`, `x/term`, `x/sys`). Binaries are statically linked with `CGO_ENABLED=0`.

```sh
sh build.sh              # 5 standard packages + 3 standalone binaries
sh build-prefix-deb.sh   # 2 prefix packages
```

File names, control fields and build IDs are generated by the scripts; the version number must be kept in sync in three places: `version` in `main.go`, `.TH` in `ylssh.1`, and `VERSION` in both build scripts.

Compile command:

```sh
CGO_ENABLED=0 go build -trimpath -buildvcs=false \
  -ldflags "-s -w -X main.version=1.2.0" -o ylssh .
```

---

## Known limitations

- An interactive shell is the only session type: there is no `ssh host command` style one-shot remote execution, and no `-t` / `-T` switches.
- No port forwarding (`-L` / `-R` / `-D`), no `-J` jump hosts, no scp/sftp.
- No configuration file, no `-i` to select a key, no `-o` for arbitrary options. Keys must live in `~/.ssh/id_*`; behaviour is tunable only through `YLSSH_LEGACY`, `YLSSH_HOME` and `SSH_AUTH_SOCK`.
- Passphrase-protected private keys are not supported (no passphrase prompt).
- The host key store is append-only; there is no `-R` style removal command, so edit `host_key` by hand.
- Remote locale and `TERM` are decided by the server; no extra environment variables are forwarded.
- Changing networks (Wi-Fi ↔ cellular) does not reconnect an existing session.
- The ARM64 / ARMv7 packages have not been fully regression-tested on real hardware; installation and connection checks were mainly done on x86-64. If something fails, please report the exact device model and error message.

---

YLSSH For Yinglian Studio. © Yinglian Studio 2026.

> Thank you for your feedback and pull requests!