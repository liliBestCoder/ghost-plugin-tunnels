# Tunnels

A [Ghost Proxifier](https://github.com/liliBestCoder) plugin: SSH tunnels and FRP client tunnels, directly or through Ghost's upstream nodes.

## English

A Ghost Proxifier plugin (built on the [Ghost Proxifier plugin SDK](https://github.com/liliBestCoder/ghost-plugin-sdk)) that keeps **SSH tunnels** (`-L` and `-R` forwards, over [russh](https://github.com/Eugeny/russh)) and **FRP client tunnels** (it runs frp's `frpc.exe`: the one in the package, or one you name) running. The connection to the SSH server or to frps is made **directly**, through **Ghost's active upstream node**, or through **a chosen Ghost node**. It runs **only inside Ghost** (1.3.0 or later), which checks its licence: you manage it from Ghost's plugin center. Started on its own, the program only says so and exits.

**There is no proxy protocol code in this plugin.** For a via-node tunnel Ghost connects through the node and hands the connected socket over (permission `upstream.connect`); the plugin only moves bytes, and the node's address and credentials never leave Ghost.

### Pricing

This is a paid plugin. In Ghost it has a **7-day free trial**; after that it needs a licence bought from Ghost's plugin store: **monthly CNY 9.9, quarterly CNY 22.9, yearly CNY 99.9**. Ghost itself enforces the licence -- the plugin's own code does not check it. The program does not run outside Ghost.

### Requirements

- Windows 10 1607 / Server 2016 or later, x64. No Visual C++ redistributable needed (static CRT).
- Hosted: Ghost Proxifier **1.3.0 or later**; an older Ghost refuses the package.
- FRP tunnels: the package includes frp 0.72.0's `frpc.exe` (see below, including what Microsoft Defender does with it); a tunnel can instead use an `frpc.exe` of your own, **0.72.0 or later**.

### Install

- **Plugin center**: install it from the Store tab of Ghost's plugins page and confirm the permissions when enabling it: `upstream.connect` (open connections through your nodes), `ghost.egress` (open direct connections of its own: a tunnel with the direct egress) and `log.write` (write to Ghost's application log).
- **Developer mode, local install**: turn on plugin developer mode in Ghost's settings, then use local install on the plugins page and pick `com.ghostproxifier.tunnels-<version>.gpkg` from a release. A local install skips the registry's signature checks -- only install packages you trust.

### frpc in the package, and Microsoft Defender

The package contains `frpc.exe` from frp 0.72.0 ([Apache-2.0](https://github.com/fatedier/frp/blob/dev/LICENSE)), unmodified: the file from `frp_0.72.0_windows_amd64.zip` of the [v0.72.0 release](https://github.com/fatedier/frp/releases/tag/v0.72.0). A release takes it only from a zip whose SHA-256 is `5197c1b69564089cdc229fc1260a0e25db1e722b1b7db45fe1542c3c43edf9ae`. An FRP tunnel whose frpc path is left empty uses this copy; you can instead give the full path of your own `frpc.exe`, 0.72.0 or later.

**Microsoft Defender** with "Potentially unwanted app blocking" turned on detects frp as `PUA:Win32/FRProxy` -- frp is a tunnelling tool, and that category covers such programs. Then:

- it may block the whole plugin package, so the plugin does not install at all -- SSH tunnels included;
- or it quarantines `frpc.exe`, and an FRP tunnel that uses the plugin's copy shows `frpc_missing`.

To let it through, allow this one detection; there is no need to turn off Defender or its PUA protection: **Windows Security → Virus & threat protection → Protection history → the `PUA:Win32/FRProxy` entry → Actions → Allow**. Then install the plugin again if it was blocked, and save a tunnel that stopped at `frpc_missing` again (it is not retried until then). Instead of allowing it, you can also give a tunnel the path of an `frpc.exe` of your own.

### Egress

- **Direct**: the plugin resolves the server and connects itself (needs `ghost.egress` when hosted).
- **Through a node**: Ghost connects through the node and hands the connection over. **Fail closed**: when the node is unreachable or Ghost refuses or is unavailable, the connection is not made -- **never retried directly**, which would quietly send the traffic from your real address.
- Without `upstream.connect`, or with Ghost unavailable, a via-node tunnel **does not run**; its status is `permission_missing`, `ghost_unavailable` or `needs_ghost`.

### LAN exposure

Listening on `0.0.0.0` or a LAN address (a `-L` forward, an FRP visitor) lets **anyone on the network** reach the target through that port. A non-loopback address therefore cannot be saved without ticking the acknowledgement in the form.

Windows Firewall asks the first time the plugin listens: **allow private networks only**. Every upgrade changes the install path (`plugins\<id>\<version>\`), so the firewall asks again.

### SSH tunnels

The plugin keeps SSH connections open and forwards ports over them, like `ssh -L` and `ssh -R`, in the management page:

- **Local (`-L`)**: this machine listens; each connection is opened by the SSH server to the target, whose name the server resolves. The listener stays bound while the tunnel reconnects; a client that connects meanwhile is closed at once. Two enabled listeners cannot share a port, within or across tunnels.
- **Remote (`-R`)**: the SSH server listens; each connection is opened by the plugin to a target on this machine or its network. The target must be a **loopback or private IP address**, not a name: anything else would turn the plugin into a proxy from the server's side.
- The connection to the SSH server takes one of three egresses: direct, the active node, or a chosen node -- and through a node it is never retried directly. Hosted, a **direct** tunnel needs Ghost's `ghost.egress` permission; without it the tunnel shows `permission_missing`.
- A dropped connection is retried after 1, 2, 4 ... up to 60 seconds. A refused login, a missing secret or an unconfirmed host key is not retried until you change that tunnel, save it again, or confirm the key.
- **Host keys**: the first connection stops and shows the server's SHA-256 fingerprint on the tunnel; compare it with the one the server's administrator gives you and confirm it. No credential is sent before that. If the key later changes, the tunnel stops again: the saved fingerprint can only be removed (and the new one then confirmed), never ignored.
- **Credentials** (a password, or a private key with an optional passphrase) are encrypted with Windows DPAPI for the current user, one file each under `secrets\`, and never shown again: when you edit a tunnel, an empty field keeps the stored one. A private key is pasted or read from a file you choose. `~/.ssh` and ssh-agent are not read.

Tunnels live in `tunnels.json` in the data directory, under one rule: a damaged file is renamed aside, never repaired (while such a copy is there, the credentials it refers to are kept too). Confirmed host keys are in `known_hosts.json`. The same through the page's API (JSON, under the management page's own address, with its checks):

| Request | Effect |
|---|---|
| `GET api/state` | `ssh`: the tunnels with their status, forwards and counters; secrets only as "set" |
| `POST api/ssh` | a new tunnel: `name`, `server {host, port}`, `user`, `auth {kind: "password"\|"key", secret, passphrase}`, `egress`, `forwards` |
| `POST api/ssh/<id>` | the whole tunnel, replaced; without `auth.secret` the stored one is kept |
| `POST api/ssh/<id>/enable`, `/disable`, `/delete` | |
| `POST api/ssh/<id>/hostkey/confirm` | `{"fingerprint": "SHA256:..."}`, exactly the one the server is showing |
| `POST api/ssh/<id>/hostkey/forget` | forgets the server's key; its tunnels ask again |

A forward is `{"dir": "local", "listen": {addr, port}, "target": {host, port}}` or `{"dir": "remote", "bind": {addr, port}, "target": {host, port}}`.

### FRP tunnels

The plugin can run [frp](https://github.com/fatedier/frp)'s client for you: one `frpc.exe` per server (frps), started, watched and stopped with the plugin. They are in the same page.

- **`frpc.exe`**: leave the path empty to use the one in the plugin's package (frp 0.72.0, see above), or give the full path of your own on a local drive, version 0.72.0 or later. The plugin never downloads frpc.
- **Proxies** open a service of this machine or its network on the server: `tcp`, `udp`, `http`, `https`, `stcp`, `xtcp`. The local target must be a **loopback or private IP address**, as for `-R`.
- **Visitors** (`stcp`, `xtcp`) listen here and reach a proxy someone else registered under that name and secret. Their port cannot also be another visitor's or a `-L` forward's.
- The connection to the server takes one of three egresses: direct, the active node, or a chosen node -- and through a node it is never retried directly. frpc itself only ever sees a loopback port of the plugin, which no other program can use. Hosted, a **direct** tunnel needs Ghost's `ghost.egress` permission.
- `xtcp` is a direct connection between the two sides. It needs egress `direct` (`xtcp_needs_direct` otherwise), and frpc then asks its default public STUN server for this machine's address.
- Adding or changing a proxy or visitor is handed to the running frpc; the others keep their connections. Anything else starts it anew.
- A dropped connection is retried, by frpc or by the plugin after 1, 2, 4 ... up to 60 seconds. A refused token (`frp_login_failed`), a missing or too old `frpc.exe` (`frpc_missing`, `frpc_too_old`) or a missing secret is not retried until you save that tunnel again.
- **Secrets** (the token, an `stcp` / `xtcp` key) are kept like the SSH ones and handed to frpc in its environment, never in a file. Like any process's environment, programs running as the same user can read it.
- `tls` (on by default) encrypts the connection to the server; frpc does **not** check who the server is.

They live in the same `tunnels.json`; frpc's own configuration and log are under `frp\<id>\` in the data directory.

| Request | Effect |
|---|---|
| `GET api/state` | `frp`: the tunnels with their status, each proxy and visitor, and counters; secrets only as "set" |
| `POST api/frp` | a new tunnel: `name`, `frpcPath` (optional; empty or left out = the plugin's own frpc), `server {host, port}`, `token`, `tls`, `egress`, `proxies`, `visitors` |
| `POST api/frp/<id>` | the whole tunnel, replaced; a `token` or `secret` left out keeps the stored one, `"token": ""` clears it |
| `POST api/frp/<id>/enable`, `/disable`, `/delete` | |

A proxy is `{"name", "type", "local": {host, port}}` with `"remotePort"` (`tcp`, `udp`), `"customDomains": [...]` and/or `"subdomain"` (`http`, `https`), or `"secret"` (`stcp`, `xtcp`). A visitor is `{"name", "type", "serverName", "secret", "listen": {addr, port}}`; a listen address other than 127.0.0.1 also needs `"lanAck": true`.

### Security

- The management page listens on `127.0.0.1` only, under a random 128-bit path prefix made at every start; it checks `Host`, requires a same-origin `Origin` and `Content-Type: application/json` on writes, and its CSP lets only Ghost's page frame it.
- The log never records client addresses, per-connection destinations, or the page's address.
- A damaged `tunnels.json` is kept under a new name (`tunnels.json.corrupt-<time>`); the plugin starts with no tunnels and the page says so.

### License

The plugin's source code is not public. This repository carries its releases (`.gpkg`, `ghost-plugin.json`, `ghost-plugin.json.sig`), the developer public key `dev-public.b64` that Ghost checks them with, and the third-party notices ([THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)): nlohmann/json (MIT), frp's `frpc.exe` (Apache-2.0) and the Rust crates linked for SSH (russh and its dependencies).

---

## 中文

一个 Ghost Proxifier 插件（基于 [Ghost Proxifier 插件 SDK](https://github.com/liliBestCoder/ghost-plugin-sdk)）：保持 **SSH 隧道**（`-L`、`-R` 转发，基于 [russh](https://github.com/Eugeny/russh)）和 **FRP 客户端隧道**（运行 frp 的 `frpc.exe`：插件包里带的那一份，或你指定的一份）运行。连 SSH 服务器或 frps 的出口可以是**直连**、**Ghost 当前激活的上游节点**，或**指定的某个 Ghost 节点**。它**只在 Ghost（≥ 1.3.0）里运行**，由 Ghost 校验许可：在 Ghost 的插件中心里管理。单独启动时，程序只给出提示并退出。

**本插件里没有任何代理协议代码。** 经节点的隧道由 Ghost 建好连接、把连好的 socket 交给本插件（权限 `upstream.connect`），本插件只搬字节，节点的地址与凭据从不离开 Ghost。

### 价格

本插件为付费插件。在 Ghost 中可**免费试用 7 天**，之后需要在 Ghost 的插件商店购买许可：**月付 ¥9.9、季付 ¥22.9、年付 ¥99.9**（人民币）。许可由 Ghost 自己校验，插件代码不检查它。程序不能在 Ghost 之外运行。

### 要求

- Windows 10 1607 / Server 2016 或更新，x64。不需要 VC++ 运行库（静态链接）。
- 托管运行：Ghost Proxifier **≥ 1.3.0**；更旧的 Ghost 会整包拒绝本插件。
- FRP 隧道：插件包里带着 frp 0.72.0 的 `frpc.exe`（见下文，含 Microsoft Defender 对它的处理）；隧道也可以改用你自己的 `frpc.exe`，**≥ 0.72.0**。

### 安装

- **插件中心**：在 Ghost 的插件页「商店」里安装，启用时确认权限：`upstream.connect`（经你的节点开连接）、`ghost.egress`（自己开直连的连接：直连出口的隧道）与 `log.write`（写 Ghost 的应用日志）。
- **开发者模式本地安装**：在 Ghost 设置里打开插件开发者模式，然后在插件页用本地安装，选 Release 里的 `com.ghostproxifier.tunnels-<版本>.gpkg`。本地安装的插件不经注册表签名校验，只装你信任的包。

### 插件包里的 frpc 与 Microsoft Defender

插件包里带着 frp 0.72.0 的 `frpc.exe`（[Apache-2.0](https://github.com/fatedier/frp/blob/dev/LICENSE)），未经修改：取自 [v0.72.0 发布](https://github.com/fatedier/frp/releases/tag/v0.72.0)的 `frp_0.72.0_windows_amd64.zip`。发版只从 SHA-256 为 `5197c1b69564089cdc229fc1260a0e25db1e722b1b7db45fe1542c3c43edf9ae` 的 zip 里取它。frpc 路径留空的 FRP 隧道用的就是这一份；你也可以填自己的 `frpc.exe` 的完整路径，版本 0.72.0 或更高。

**Microsoft Defender** 开着「拦截可能不需要的应用」（PUA 拦截）时，会把 frp 判为 `PUA:Win32/FRProxy`——frp 是隧道工具，这一类程序正在该类别之内。这时：

- 它可能拦下整个插件包，插件根本装不上——SSH 隧道也一样；
- 或者把 `frpc.exe` 隔离，用插件自带 frpc 的 FRP 隧道显示 `frpc_missing`。

要放行，只允许这一条检测即可，不需要关闭 Defender 或它的 PUA 防护：**Windows 安全中心 → 病毒和威胁防护 → 保护历史记录 → `PUA:Win32/FRProxy` 那一条 → 操作 → 允许**。之后，插件被拦过就重新安装；停在 `frpc_missing` 的隧道要重新保存一次（在那之前不会重试）。不想放行的话，也可以给隧道填你自己的 `frpc.exe` 的路径。

### 出口

- **直连**：本插件自己解析服务器地址并连接（托管运行时需要 `ghost.egress`）。
- **经节点**：Ghost 经该节点建连接后交给本插件。**失败即关闭**：节点连不上、Ghost 拒绝或不可用时，连接不会建立，**绝不回落直连**——否则流量会悄悄用你的真实地址出去。
- 未授予 `upstream.connect` 或 Ghost 不可用时，经节点的隧道**不运行**，状态分别是 `permission_missing` / `ghost_unavailable` / `needs_ghost`。

### 局域网暴露

监听 `0.0.0.0` 或局域网地址（`-L` 转发、FRP 访问者）时，**局域网里任何人**都能经这个端口访问目标。所以非回环地址必须在表单里勾选确认才能保存。

Windows 防火墙会在第一次监听时弹框：**只允许「专用网络」**。插件每次升级，安装路径（`plugins\<id>\<版本>\`）都会变，防火墙会再问一次。

### SSH 隧道

插件保持 SSH 连接并在其上转发端口，相当于 `ssh -L` 与 `ssh -R`，在管理页里管理：

- **本地转发（`-L`）**：本机监听，每条连接由 SSH 服务器去连目标，目标主机名也由服务器解析。隧道重连期间监听不释放，这时连进来的客户端会被立即关掉。启用的监听端口不能重复，同一条隧道内或不同隧道之间都一样。
- **远程转发（`-R`）**：SSH 服务器监听，每条连接由插件去连本机或局域网里的目标。目标必须是**回环或私网 IP 地址**，不能是主机名：否则插件就成了服务器那一侧的代理。
- 连 SSH 服务器的出口有三种：直连、激活节点或指定节点；经节点失败时绝不回落直连。托管运行时，**直连**的隧道需要 Ghost 的 `ghost.egress` 权限，没有则显示 `permission_missing`。
- 断线后按 1、2、4……最多 60 秒的间隔重试。登录被拒、机密缺失或主机指纹未确认时不重试，直到你修改或重新保存这条隧道，或确认指纹。
- **主机指纹**：第一次连接会停下，在隧道上给出服务器的 SHA-256 指纹；请与服务器管理员给的核对，一致再确认，确认之前不发送任何凭据。之后指纹变了，隧道会再次停下——只能删除已保存的指纹再重新确认，不能忽略。
- **凭据**（密码，或私钥加可选口令）用 Windows DPAPI 按当前用户加密，每项一个文件，存在 `secrets\` 下，之后不再显示；编辑隧道时留空就是不改。私钥可以粘贴，也可以从你选的文件读入。插件不读 `~/.ssh`，也不连 ssh-agent。

隧道存在数据目录的 `tunnels.json`，规矩是：文件损坏时改名保留，从不修补（改名的副本还在时，它引用的凭据也会保留）。已确认的指纹在 `known_hosts.json`。也可以走管理页的 API（JSON，走管理页自己的地址与校验）：

| 请求 | 作用 |
|---|---|
| `GET api/state` | `ssh`：隧道及其状态、转发与计数；机密只显示「已设置」 |
| `POST api/ssh` | 新建隧道：`name`、`server {host, port}`、`user`、`auth {kind: "password"\|"key", secret, passphrase}`、`egress`、`forwards` |
| `POST api/ssh/<id>` | 整条替换；不带 `auth.secret` 时沿用已存的 |
| `POST api/ssh/<id>/enable`、`/disable`、`/delete` | |
| `POST api/ssh/<id>/hostkey/confirm` | `{"fingerprint": "SHA256:..."}`，必须正是服务器此刻给出的那个 |
| `POST api/ssh/<id>/hostkey/forget` | 删除该服务器的指纹，连它的隧道会重新询问 |

一条转发写作 `{"dir": "local", "listen": {addr, port}, "target": {host, port}}` 或 `{"dir": "remote", "bind": {addr, port}, "target": {host, port}}`。

### FRP 隧道

插件可以替你运行 [frp](https://github.com/fatedier/frp) 的客户端：每台服务器（frps）一个 `frpc.exe`，由插件启动、看护和停止。同样在管理页里管理。

- **`frpc.exe`**：路径留空即用插件包里带的那一份（frp 0.72.0，见上文），也可以填你自己的、在本地磁盘上的完整路径，版本 0.72.0 或更高。插件从不下载 frpc。
- **代理**把本机或局域网里的服务开到服务器上：`tcp`、`udp`、`http`、`https`、`stcp`、`xtcp`。本地目标必须是**回环或私网 IP 地址**，与 `-R` 相同。
- **访问者**（`stcp`、`xtcp`）在本机监听，连到别人用同一个名字和密钥登记的代理。它的端口不能与别的访问者或 `-L` 转发重复。
- 连服务器的出口有三种：直连、激活节点或指定节点；经节点失败时绝不回落直连。frpc 自己只看得到插件开的一个回环端口，其他进程用不了这个端口。托管运行时，**直连**的隧道需要 Ghost 的 `ghost.egress` 权限。
- `xtcp` 是两端之间的直接连接，只能用于直连出口（否则 `xtcp_needs_direct`），并且 frpc 会向它默认的公共 STUN 服务器查询本机地址。
- 增改代理或访问者会交给正在运行的 frpc，其余代理的连接不受影响；改别的则重新启动它。
- 断线由 frpc 自己重连，或由插件按 1、2、4……最多 60 秒的间隔重启。令牌被拒（`frp_login_failed`）、`frpc.exe` 找不到或太旧（`frpc_missing`、`frpc_too_old`）、机密缺失时不重试，直到你重新保存这条隧道。
- **机密**（令牌、`stcp` / `xtcp` 的密钥）的存法与 SSH 的相同，经环境变量交给 frpc，从不写进文件。与任何进程的环境变量一样，同一用户运行的程序读得到它。
- `tls`（默认开启）加密到服务器的连接；frpc **不**核对服务器的身份。

它们存在同一个 `tunnels.json`；frpc 自己的配置和日志在数据目录的 `frp\<id>\` 下。

| 请求 | 作用 |
|---|---|
| `GET api/state` | `frp`：隧道及其状态、每个代理与访问者、计数；机密只显示「已设置」 |
| `POST api/frp` | 新建隧道：`name`、`frpcPath`（可选；留空或不带即用插件自带的 frpc）、`server {host, port}`、`token`、`tls`、`egress`、`proxies`、`visitors` |
| `POST api/frp/<id>` | 整条替换；不带 `token` 或 `secret` 时沿用已存的，`"token": ""` 清除它 |
| `POST api/frp/<id>/enable`、`/disable`、`/delete` | |

一个代理写作 `{"name", "type", "local": {host, port}}`，另加 `"remotePort"`（`tcp`、`udp`）、`"customDomains": [...]` 与/或 `"subdomain"`（`http`、`https`），或 `"secret"`（`stcp`、`xtcp`）。一个访问者写作 `{"name", "type", "serverName", "secret", "listen": {addr, port}}`；监听地址不是 127.0.0.1 时还要 `"lanAck": true`。

### 安全

- 管理页只监听 `127.0.0.1`，地址带一个每次启动随机生成的 128 位路径前缀；校验 `Host`，写操作要求同源 `Origin` 与 `Content-Type: application/json`；CSP 只允许 Ghost 的页面嵌入它。
- 日志从不记录客户端地址与逐连接的目的地，也从不记录页面地址。
- `tunnels.json` 损坏时改名保留（`tunnels.json.corrupt-<时间>`），以空表启动，页面提示。

### 许可

插件源码不公开。本仓库存放它的发布（`.gpkg`、`ghost-plugin.json`、`ghost-plugin.json.sig`）、Ghost 用来校验它们的开发者公钥 `dev-public.b64`，以及第三方声明（[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)）：nlohmann/json（MIT）、frp 的 `frpc.exe`（Apache-2.0），以及为 SSH 链接的 Rust 包（russh 及其依赖）。
