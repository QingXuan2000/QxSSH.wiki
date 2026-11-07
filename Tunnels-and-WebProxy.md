# 端口转发与内网 Web 代理

---

## 端口转发（tunnel）

支持四种类型：

| 类型 | 说明 | 监听位置 | 数据流 |
| --- | --- | --- | --- |
| `local` | 本地转发 | 本机（仅回环） | 本机端口 → SSH 通道 → 远端 target |
| `remote` | 远程转发 | 远端 | 远端端口 → SSH 通道 → 本机 target |
| `dynamic` | 动态 SOCKS5 | 本机（仅回环） | 本机端口作为 SOCKS5 代理 → SSH 通道 |
| `local` + `proto=udp` | UDP 转发 | 本机（仅回环，UDP 套接字） | 本机 UDP 端口 → 帧化 TCP → SSH 通道 → 远端临时目录中继 → 远端 UDP 服务 |
| `tun` | 三层隧道 | 本机虚拟网卡 + 远端 sshd TUN 设备 | 本机 IP 层 → `tun@openssh.com` 通道 → 远端 TUN 设备 → 远端路由 |

**启动参数**（`POST tunnel/start`）：

| 字段 | 说明 |
| --- | --- |
| `hostId` | 经哪台主机转发 |
| `type` | `local` / `remote` / `dynamic` / `tun` |
| `proto` | `tcp`（缺省）/ `udp` / `tun`。`udp` 只允许与 `type=local` 组合，`tun` 只允许与 `type=tun` 组合 |
| `udp` | 布尔，只对 `type=dynamic` 有效：打开后这条 SOCKS5 代理额外接受 `UDP ASSOCIATE`（`CMD=3`） |
| `bind` | 监听地址（local/dynamic 仅允许回环：`127.0.0.1`/`localhost`/`::1`） |
| `port` | 监听端口（0–65535，0 表示自动） |
| `target` | 目标 `host:port`（local/remote 必填；dynamic 不需要） |
| `tunAddr` | 本机隧道地址，CIDR，如 `10.99.0.1/30`（`type=tun` 必填） |
| `tunPeer` | 远端对端地址，裸 IP，如 `10.99.0.2`；留空则跳过远端地址配置 |
| `tunRoutes` | 走隧道的网段数组，如 `["10.0.0.0/8"]`；留空只建点对点链路 |
| `tunLocal` | 本机设备单元号，`-1` 由内核分配（缺省 0） |
| `tunRemote` | 远端设备单元号，`-1` 让 sshd 自选（缺省 0） |
| `tunMtu` | 链路 MTU，576–9000（缺省 1420） |

**其它端点**：

| 端点 | 权限 | 说明 |
| --- | --- | --- |
| `POST tunnel/start` | `tunnel:start` 或 `tunnel:tcp:local` / `tunnel:tcp:remote` / `tunnel:tcp:socks` / `tunnel:udp:local` / `tunnel:tun`；带 `udp=true` 时另需 `tunnel:udp:socks` | 启动 |
| `GET tunnel/list` | `tunnel:list` | 列举 |
| `POST tunnel/stop` | `tunnel:stop` 或 `tunnel:tcp:stop` / `tunnel:udp:stop` / `tunnel:tun:stop` | 停止 |

> 安全：本地 / 动态转发等于在本机开一条通往目标内网的通道，因此只允许绑定回环；本机其它进程与浏览器都能借道。

### UDP 转发（proto=udp）

SSH 通道只承载 TCP 流，没有 UDP 的 -L/-R 对应物。QxSSH 的做法是三段接力：

1. **本机 UDP 套接字**：在 `bind:port`（仅回环）上 `net.ListenUDP`，接住客户端数据报。
2. **帧化过 SSH**：每个数据报加 2 字节大端长度前缀（`uint16`，帧体上限 65535），写进一条 direct-tcpip 通道——复用的仍是那条 22 端口的 TCP 连接。
3. **远端中继**：启动时把内嵌的 `udpagent.py` 从 stdin 写入远端 `$TMPDIR`（缺省 `/tmp`），命名 `qxssh-udp-<12 位 hex>.py`，`chmod 700` 后以 `--host 127.0.0.1 --port 0 --target <host:port>` 执行；中继在自己选到的 TCP 端口上 accept，把帧拆开后转成真实 UDP 报文发往 target。

按客户端源地址分通道：每个 `IP:port` 开一条独立 SSH 通道，中继侧为它建独立的上游 UDP socket，因此远端服务看到的是不同源端口，回包能精确回到对应客户端。通道空闲 90s（`udpPeerIdleTTL`）由 janitor 每 20s 清理一次。

停止时：关本机套接字 → 关所有通道 → `kill -9 <中继 pid>` → `rm -f <中继文件>`。

远端前置条件：需要有 `python3` 或 `python`（`command -v` 探测），缺解释器时启动直接报错，不会静默降级。

回包形状（`POST tunnel/start`，`proto=udp`）：

```json
{
  "id": "u1",
  "hostId": "h1",
  "hostName": "edge",
  "type": "local",
  "proto": "udp",
  "listen": "127.0.0.1:5353",
  "target": "8.8.8.8:53",
  "agent": "/tmp/qxssh-udp-6f3a9c1b2d4e.py",
  "agentPort": 41237,
  "startedAt": "2026-10-23T09:12:44+08:00"
}
```

`agent` 与 `agentPort` 是远端实况的自证：中继文件路径、中继在远端回环上监听的 TCP 端口。


## 内网 Web 代理（webproxy）

把远端内网的 HTTP(S) 服务**反向代理到本机** `127.0.0.1:<随机端口>`，让浏览器正常访问内网控制台：

| 端点 | 权限 | 说明 |
| --- | --- | --- |
| `POST webproxy/start` | `webproxy:start` | 参数：`hostId`、`target`(host:port)、`tls`(bool) |
| `GET webproxy/state?id=ID` | `webproxy:start` | 返回该实例最近一次**文档级**请求的轨迹：`{ id, url, target, upstream, path, query, status, error, hits, at }` |
| `POST webproxy/stop` | `webproxy:stop` | 停止 |

代理会：

- 去除 `X-Frame-Options` / CSP，使页面可在内嵌浏览器中打开；
- 放宽 Cookie（去 `Domain` / `Secure`）；
- 跟随上游重定向（最多 5 次）；
- 抹掉正文中的上游 origin 字符串（仅文本类型，≤8MB）；
- 注入 `X-Forwarded-For: 127.0.0.1` 并删除各类真实 IP 头。

`webproxy/state` 只统计「地址栏级导航」：优先看 `Sec-Fetch-Dest` 是否为 `document`/`iframe`/`frame`，缺省时看 `Accept` 是否含 `text/html`。子资源只累加 `hits`，不会用自己的 404/500 覆盖状态栏。`at` 是 Unix 毫秒。

### 内嵌模式（iframe）

「浏览器」应用的「内嵌窗口」页签把这台反向代理直接挂在应用内的 `<iframe>` 上，行为细节：

- **路径保留**：地址栏输入的 `http://host:8080/app/login?x=1` 会被拆成 `target=host:8080` 与 `path=/app/login?x=1`，iframe 指向 `<代理地址>/app/login?x=1`，不是根路径。
- **实例复用**：同一 `scheme:host:port` 只建一个代理实例，后退/前进复用同一个本地端口，不会因为退一页就把实例停掉。所有建过的实例 id 记在会话里，停止或关窗时统一收摊。
- **历史与地址栏**：历史条目自带代理实例与路径；页面在 iframe 内自己跳转时，按 `webproxy/state` 回报的 `path` + `query` 追加一条历史并同步地址栏（地址栏聚焦时不覆盖输入）。
- **刷新**：跨源 iframe 调不到 `contentWindow.location.reload()`，实现上是把 `src` 先切 `about:blank`、40ms 后切回真实地址，强制浏览器重新发文档请求。
- **加载状态**：`load` 事件到达前状态栏显示「正在加载页面…」，15s 未到达转「加载较慢」；代理回报 `error` 显示「转发失败：…」，`status>=500` 显示「目标返回 <code>」。
- **沙箱**：iframe 带 `sandbox`（保留脚本、同源存储、表单、弹窗、下载，挡住整页顶掉宿主）与 `allow`（剪贴板、全屏、自动播放、加密媒体），补 `allowfullscreen` 与 `referrerpolicy=no-referrer`。
- **出口**：三点菜单与侧栏都能「在系统浏览器打开」当前代理页地址——某些站点在内嵌窗口里本来就不正常，直连同一代理地址即可。
- **模式切换**：切到 `SOCKS5 代理` 页签时内嵌面板收起（代理实例与历史都保留），切回 `内嵌窗口` 时自动回到最近一页；两个页签的代理行与状态各自独立，不会互相串信息。

## 对应的应用

- 「端口转发」内置应用：图形化管理转发。
- 「浏览器」内置应用：内置浏览器，用于访问内网 Web 控制台 / 设备面板。

## 典型用法（SDK）

```js
import * as api from '/assets/js/core/qxssh-api.js';

// 本地转发：本机 8080 → 远端 db:5432
await api.sysCall?.('tunnel/start', { hostId, type: 'local', bind: '127.0.0.1', port: 8080, target: 'db:5432' });

// 内网 Web 代理
const wp = await api.startWebProxy(hostId, 'router:80', false);
console.log(wp.url); // http://127.0.0.1:xxxxx
```

### SOCKS5 UDP ASSOCIATE（`type=dynamic` + `udp=true`）

标准的 SOCKS5 `UDP ASSOCIATE`（`CMD=3`）让客户端把 UDP 数据报交给代理发出去。QxSSH 在动态转发上把这条命令接住，链路是这样接的：

1. **协商**：客户端连到代理端口，握手后发 `VER=5 CMD=3 RSV=0 ATYP|ADDR|PORT`（客户端打算用哪个源地址发包，全 0 表示不限定）。宿主回 `VER=5 REP=0 RSV=0 ATYP|BND.ADDR|BND.PORT`——BND 是宿主新开的那个本地 UDP 端口，客户端把数据报发到这里。
2. **源锁定**：`lockPeer` 记下允许发包的源地址。请求里点名了 `host:port` 就锁 `IP:port`；只给了全 0 就锁控制连接的 IP、端口不限定。别的地址发来的包直接丢。
3. **解封装**：每个数据报按 `RSV(2) FRAG(1) ATYP|ADDR|PORT DATA` 解析。`FRAG != 0` 的分片包不支持（直接丢弃，不静默重组），`ATYP` 支持 IPv4 / 域名 / IPv6。
4. **分目标建通道**：每个 `host:port` 对应一条 SSH `direct-tcpip` 通道，通道上跑的是和在用的 `udpagent.py` 同一份中继，只是以 `--any` 启动——中继不再连固定目标，而是从每帧的地址头里读出目的地址，按 IPv4/IPv6 各自开一个上游 UDP socket 发出去。
5. **回包**：中继收到应答后，把**应答方的真实地址**编进 `ATYP|ADDR|PORT` 前缀、前加 2 字节大端长度，沿原通道回传；宿主拆掉长度头后补 3 字节 `RSV+FRAG` 写回客户端。因此客户端看到的源地址就是它真的在对话的那台主机。

生命周期：

- 控制连接断开（`io.Copy(io.Discard, ctl)` 返回）→ 关本地 UDP 端口、关该关联的所有目标通道。
- 关联空闲 `socksAssocIdleTTL=5m` 回收；中继进程在关联数归零且空闲 `socksAgentIdleTTL=10m` 后 `kill -9` 并 `rm -f` 掉远端脚本。
- 停止整条隧道（`tunnel/stop`）会同时关掉监听端口和这条动态转发挂着的 UDP 面。

权限：建这条隧道要求 `tunnel:udp:socks`（外加 `tunnel:start` 或 `tunnel:tcp:socks` / `tunnel:local` 任一）。

```js
// 带 UDP 的动态代理：浏览器把 UDP 也交给它
const proxy = await sysCall('tunnel/start', {
  hostId, type: 'dynamic', bind: '127.0.0.1', port: 0, udp: true,
});
// → { id: 't1', type: 'dynamic', proto: 'tcp', udp: true, listen: '127.0.0.1:52341', proxy: 'socks5://127.0.0.1:52341' }
```

「浏览器」应用的这个开关在工具栏后退按钮左侧的三点「更多选项」菜单里：点开后菜单项「转发 UDP 数据」带勾选态与 `TCP + UDP` / `仅 TCP` 提示，打开后它建隧道时带 `udp: true`；按钮右上角的小圆点表示当前处于开启态。菜单底部只读显示代理监听为 `127.0.0.1:auto`（端口由系统分配）。

三点按钮在两种模式下都在，但内容不同：`SOCKS5 代理` 模式下是上面这套 UDP 开关与监听信息；`内嵌窗口` 模式下换成当前页的操作项（在系统浏览器打开、复制代理页地址、刷新、关闭内嵌会话）。内嵌模式不经过隧道，所以 UDP 开关不会出现在它的菜单里。

## TUN 隧道（type=tun）

前面的转发都停在 TCP 或 UDP 端口上，TUN 隧道把整条 IP 层搬过去：本机出现一块虚拟网卡，远端 sshd 打开一块 TUN 设备，两块设备被配成点对点链路，中间走 SSH 的 `tun@openssh.com` 通道。远端不需要任何常驻程序、不落任何文件、不需要解释器，只用到现有 sshd 的隧道设备转发。

### 原理与线格式

1. **通道申请**：客户端发 `CHANNEL_OPEN`，类型 `tun@openssh.com`，附加数据 8 字节——`mode` 与 `unit` 两个大端 u32。`mode=1` 是 `SSH_TUNMODE_POINTOPOINT`（`2` 是 ethernet，QxSSH 只用 `1`）；`unit=0x7fffffff` 是 `SSH_TUNID_ANY`，让 sshd 自己挑空闲单元，否则要求 `tun<unit>` 正好空闲。
2. **通道内是裸 IP 包**：point-to-point 模式没有 4 字节地址族前缀，一条 `CHANNEL_DATA` 就是输出方向上的一个 IP 包；读方向上游离不出包边界。
3. **切包**：x/crypto 的 `ssh.Channel` 是字节流，`Read` 会把相邻 `CHANNEL_DATA` 拼在一起返回。收方向上 QxSSH 用 `ipReframer` 按 IP 头里的长度字段重新切：IPv4 看 offset 2 的 total length，IPv6 看 offset 4 的 payload length 再加 40。发方向上，超过 32768 字节（x/crypto `channelMaxPacket`）的包直接丢弃——否则 `Write` 会把它拆成多条 `CHANNEL_DATA`，远端就会当成两个包。MTU 上限 9000，正常不会触发这一条。

### 前提

远端（改完 `/etc/ssh/sshd_config` 后执行 `systemctl reload sshd` 或 `service sshd reload`）：

```
PermitTunnel point-to-point
```

- `PermitTunnel` 缺省是 `no`，不开就一律拒绝。
- `~/.ssh/authorized_keys` 里那把钥匙不能带 `restrict` 或 `tunnel="no"`，否则同样拒绝。
- `/dev/net/tun` 必须存在（内核带 `CONFIG_TUN`，容器里要显式映射）。
- 打开设备需要 root：用 root 登录，或管理员预先 `ip tuntap add dev tun0 mode tun user <user>` 建持久设备并把单元号通过 `tunRemote` 固定。
- `AllowTcpForwarding` 与 `PermitOpen` 管不到 TUN 通道，不用为它调整。

本机侧（三家平台各有实现，都在 `internal/tunnel/` 下按 build tag 分开）：

- Linux（`tundev_linux.go`）：打开 `/dev/net/tun` 并 `TUNSETIFF`，`IFF_TUN|IFF_NO_PI`，需要 root 或 `CAP_NET_ADMIN`。
- Windows（`tundev_windows.go`）：走 WinTun 驱动，`wintun.dll` 放在程序目录、系统目录，或用环境变量 `QXSSH_WINTUN_DLL` 指到具体路径；适配器名形如 `QxSSHTun1`。
- macOS（`tundev_darwin.go`）：`socket(AF_SYSTEM, SOCK_DGRAM, SYSPROTO_CONTROL)` + `ioctl(CTLIOCGINFO)` + `connect(sockaddr_ctl)` 打开系统自带的 `utun`，需要 root，不需要任何驱动；设备名由内核分配，用 `UTUN_OPT_IFNAME` 读回真实名字（形如 `utun3`）。utun 收发时多带的 4 字节地址族头在这一层剥掉与补上，通道上仍然是裸 IP 包。

Windows 与 macOS 只自动配置 IPv4（`tunIPv4Only`）：netsh 与 ifconfig 的 IPv6 各要另一套命令，收到 IPv6 的 `tunAddr` 会直接报错，改用 IPv4 地址即可。

### 配置步骤

本机（`tunConfigSteps`）：

```
Linux:   ip addr add <tunAddr> peer <tunPeer> dev <dev>
         ip link set dev <dev> mtu <tunMtu>
         ip link set dev <dev> up
         ip route add <route> dev <dev>          # 每个 tunRoutes 一条
Windows: netsh interface ipv4 set address name="<dev>" source=static address=<addr> mask=<mask>
         netsh interface ipv4 set subinterface "<dev>" mtu=<tunMtu> store=persistent
         netsh interface ipv4 add route <route> "<dev>"   # 每个 tunRoutes 一条
macOS:   ifconfig <dev> inet <addr> <tunPeer> netmask 255.255.255.255 up
         ifconfig <dev> mtu <tunMtu>
         route -n add -net <route> -interface <dev>       # 每个 tunRoutes 一条，/32 用 -host
```

远端（`setupRemoteTun`，会话是 root 时自动执行）：

```
ip addr add <tunPeer>/<bits> dev <remoteDev>
ip link set dev <remoteDev> mtu <tunMtu>
ip link set dev <remoteDev> up
sysctl -w net.ipv4.ip_forward=1
```

- `tunRemote=-1` 时 sshd 自选单元，实际设备名回填到 `Running.tunRemoteDev`。
- 远端会话不是 root 时打开设备这一步就失败（提示 `connect failed`）；能打开但没权限配地址时 QxSSH 不做改动，把该执行的命令原文放进 `Running.tunNote`。
- `sysctl` 只影响本次运行；要长期生效另写 `/etc/sysctl.d/`。

### 请求与返回

```js
await sysCall('tunnel/start', {
  hostId,
  type: 'tun',
  tunAddr: '10.99.0.1/30',
  tunPeer: '10.99.0.2',
  tunRoutes: ['192.168.50.0/24'],
  tunLocal: 0,
  tunRemote: -1,
  tunMtu: 1420,
});
```

```json
{
  "id": "t7",
  "type": "tun",
  "proto": "tun",
  "listen": "tun0",
  "target": "10.99.0.2,192.168.50.0/24",
  "tunRemoteDev": "tun1",
  "tunNote": "远端非 root，未自动配置：需要手工 ip addr add 10.99.0.2/30 dev tun1; ip link set tun1 up"
}
```

- `listen` 是本机设备名（Linux `tun0`、Windows `QxSSHTun1`、macOS `utun3` —— macOS 的名字由内核分配，用 `UTUN_OPT_IFNAME` 读回，不一定等于你指定的单元号），不是 `host:port`。
- 权限：`tunnel:tun`（危险级 3），停止用 `tunnel:tun:stop`（危险级 2），旧键 `tunnel:start` / `tunnel:stop` 仍可代偿。
- 只承载单播：point-to-point 链路对端固定，广播与组播不会过去。

### 验证

```bash
# 本机设备起来了吗
ip -br addr show tun0                      # Windows: netsh interface ipv4 show addresses QxSSHTun1
                                           # macOS:   ifconfig utun3

# 点对点链路通吗（配了 tunPeer 才有回包）
ping -c 3 -M do -s 1392 10.99.0.2

# 远端设备在同一链路上吗
ssh <user>@<host> 'ip -br addr show tun1; ip route'

# 内网目标是否走隧道（应当从 tun 出去）
ip route get 192.168.50.10                 # Windows: Find-NetRoute -RemoteIPAddress 192.168.50.10
                                           # macOS:   route -n get 192.168.50.10
```

停止用 `tunnel/stop`（带 `id`）：先关本机设备，再关通道；Windows 还会清掉 wintun 适配器，Linux 与 macOS 关掉 fd 设备即消失，不留持久状态。远端那块 `tunN` 随通道关闭由 sshd 释放。

## 对应的应用补充

「端口转发」应用的类型筛选多了 `TUN` 一项（值为 `tun`），选中后表单换成隧道地址 / 对端地址 / 单元号 / MTU / 路由五个字段；列表里这类记录的类型列显示 `TUN`，协议列显示 `IP`。
