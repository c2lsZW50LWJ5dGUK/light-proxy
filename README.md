# Light-Proxy

极简、轻量、寄生于标准 HTTP/2 `POST` 全双工流的 TCP/UDP 代理工具（单二进制，零外部依赖）。

## 核心特性

- **标准 HTTP/2 载体**：走标准 `POST` 全双工流与 Cookie 鉴权（HMAC-SHA256 + 60s 时间窗 + 120s 防重放），未鉴权与非代理请求透明回落到自定义站点或静态目录。
- **浏览器 TLS 指纹与复用**：客户端采用 uTLS Chrome 指纹（ALPN `["h2", "http/1.1"]` 并强校验协商为 `h2`），支持 TLS 1.3 Session 复用、0-RTT 首包合并、TCP 半关闭与握手随机填充。
- **自适应连接池与弱网自愈**：
  - 多槽位按活跃流负载均衡 + 外层 TCP RTT 优选与慢槽平滑淘汰；
  - **Make-Before-Break 软轮换**（预热就绪才切换，建连受阻时保留活连接并指数退避）；
  - 旧连接失效透明重试、双栈 1.5s Happy Eyeballs 竞速与坏族冷却；
  - Linux 客户端自动通过 `TCP_INFO` 观测路径 PMTU 与重传率，并在黑洞/高重传时通过单 socket `TCP_MAXSEG` 动态钳位 MSS（无需 root，不修改系统路由）；
  - 双向随机 `35~50s` `FRAME_PAD` 保活、收紧内核 KeepAlive（`20s/5s×3`）与客户端 `150s` 静默黑洞看门狗。
- **服务端自终结 TLS 与防滥用回落**：内置按文件 `mtime` 自动热重载证书；支持透明回落到任意 `http(s)://` 站点（自动剥离代理 `Cookie` 与上游 `Alt-Svc`、重写跳转、防环路，内置 `10 MiB` 请求体上限 / `32` 并发隔离 / `30s` 超时）或本地静态目录；默认拦截私网/回环/CGNAT/保留地址防 SSRF。
- **本地可观测 JSON API**：默认仅监听回环地址，提供 `/healthz`、`/status`、`/connections`。

## 下载与校验

从 Releases 页面下载对应平台的预编译二进制文件与 `SHA256SUMS.txt`：

| 平台 | 架构 | 文件名 |
| --- | --- | --- |
| Linux | x86_64 (amd64) | `light-proxy-linux-amd64` |
| Linux | ARM64 (aarch64) | `light-proxy-linux-arm64` |
| Linux | ARMv7 | `light-proxy-linux-armv7` |
| macOS | Apple Silicon (arm64) | `light-proxy-darwin-arm64` |
| macOS | Intel (amd64) | `light-proxy-darwin-amd64` |
| Windows | x64 (amd64) | `light-proxy-windows-amd64.exe` |

校验 SHA256：

```sh
# Linux
sha256sum -c --ignore-missing SHA256SUMS.txt

# macOS
shasum -a 256 -c --ignore-missing SHA256SUMS.txt
```

```powershell
# Windows (PowerShell)
Get-FileHash .\light-proxy-windows-amd64.exe -Algorithm SHA256
```

## 快速开始

### 1. 生成共享密钥（PSK）

```sh
light-proxy gen-psk
```

### 2. 启动服务端

参考 [`examples/server.json`](examples/server.json) 填入密钥、证书与回落站点后启动：

```sh
light-proxy server -c server.json
```

### 3. 启动客户端

参考 [`examples/client.json`](examples/client.json) 填入服务端地址与密钥后启动，本地将暴露标准 SOCKS5（支持 TCP + UDP ASSOCIATE）：

```sh
light-proxy client -c client.json
```

### 命令行参数

| 子命令 / 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `gen-psk` | — | 生成 32 字节 Base64URL 随机密钥 |
| `server -c <file>` | `server.json` | 指定服务端 JSON 配置文件 |
| `server -api <addr\|off>` | `127.0.0.1:18081` | 本地只读 JSON API 地址，`off` 或空字符串关闭 |
| `client -c <file>` | `client.json` | 指定客户端 JSON 配置文件（支持单对象或对象数组） |
| `client -listen <addr>` | — | 覆写监听地址（多上游模式下仅填逗号分隔 host，保留各配置端口） |
| `client -api <addr\|off>` | `127.0.0.1:10800` | 本地只读 JSON API 地址，`off` 或空字符串关闭 |
| `-v` | `false` | 开启 Debug 级别日志 |

> 日志与 API 时间戳默认读取环境变量 `TZ`（未设置时使用 `Asia/Hong_Kong`）。

## 配置说明

### 服务端配置（`server.json`）

| 字段 | 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `listen` | `string` | 是 | — | 监听地址，如 `127.0.0.1:18080` 或 `:443` |
| `api_listen` | `string` | 否 | `127.0.0.1:18081` | 本地可观测 API 监听地址（优先级低于 `-api` 参数） |
| `path` | `string` | 否 | `/api/v1/sync` | HTTP/2 代理流路径，须与客户端一致 |
| `cookie_name` | `string` | 否 | `sid` | 鉴权 Cookie 名称，须与客户端一致 |
| `psks` | `string[]` | 是 | — | 允许的共享密钥列表（支持多密钥平滑轮换） |
| `tls_cert` | `string` | 否 | `""` | TLS 证书文件路径（与 `tls_key` 同时设置时开启原生 TLS + 每 30s 自动按 mtime 热重载；留空则以 h2c/HTTP1 运行） |
| `tls_key` | `string` | 否 | `""` | TLS 私钥文件路径 |
| `fallback` | `string` | 否 | `""` | 未鉴权或非代理请求回落目标：留空返回 `404`；`http(s)://...` 透明反代到目标站点；其余路径作为本地静态文件目录 |
| `ip_version` | `string` | 否 | `ipv4-prefer` | 出站目标拨号 IP 偏好：`dual` / `ipv4` / `ipv6` / `ipv4-prefer` / `ipv6-prefer` |
| `allow_private` | `bool` | 否 | `false` | 是否允许转发至私网/回环/CGNAT/保留网段（默认禁用防 SSRF） |
| `dial_timeout_sec` | `int` | 否 | `10` | 出站 TCP 建连超时（秒） |
| `udp_idle_sec` | `int` | 否 | `120` | UDP 会话空闲回收超时（秒） |

### 客户端配置（`client.json`）

支持单个 JSON 对象，或由多个对象组成的 JSON 数组（单进程同时管理多个上游 SOCKS5 入口）。

| 字段 | 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `name` | `string` | 否 | `""` | 上游名称标识（用于日志与 `/status`、`/connections` 过滤） |
| `listen` | `string` | 否 | `127.0.0.1:10808` | 本地 SOCKS5 监听地址，支持逗号分隔多地址 |
| `server` | `string` | 是 | — | 远端服务器 `host:port`，如 `example.com:443` |
| `sni` | `string` | 否 | `server` 的主机名 | TLS SNI 与 HTTP `Host` 头 |
| `ip_version` | `string` | 否 | `ipv6-prefer` | 外层拨号 IP 偏好：`dual` / `ipv4` / `ipv6` / `ipv4-prefer` / `ipv6-prefer` |
| `path` | `string` | 否 | `/api/v1/sync` | HTTP/2 代理流路径，须与服务端一致 |
| `cookie_name` | `string` | 否 | `sid` | 鉴权 Cookie 名称，须与服务端一致 |
| `psk` | `string` | 是 | — | 共享密钥（须命中服务端 `psks` 之一） |
| `pool_size` | `int` | 否 | `4` | 外层 HTTP/2 连接池槽位数，范围 `[1, 8]` |
| `rotate_min_sec` | `int` | 否 | `300` | 单条外层连接随机轮换最短时长（秒） |
| `rotate_max_sec` | `int` | 否 | `3 × rotate_min_sec` | 单条外层连接随机轮换最长时长（秒） |
| `rotate_max_mb` | `int` | 否 | `512` | 单条外层连接轮换流量上限（MiB，实际在 `[max/2, max]` 随机） |
| `udp_idle_sec` | `int` | 否 | `120` | 本地 UDP 关联空闲超时（秒） |
| `tcp_mss` | `int` | 否 | `0` | Linux 外层 `TCP_MAXSEG` 控制：`0` 自动 PMTU/黑洞探测；`[536, 1460]` 固定钳位；`-1` 禁用 |
| `insecure_h2c` | `bool` | 否 | `false` | 仅限本地调试：关闭 TLS 直接走明文 h2c |

## 部署模式与配置示例

全部开箱可用示例位于 [`examples/`](examples/) 目录：

| 示例文件 | 适用场景 |
| --- | --- |
| [`examples/server.json`](examples/server.json) | **推荐**：服务端自终结 TLS + 第三方回落（搭配 Caddy `layer4` 或直听 `:443`） |
| [`examples/server-h2c.json`](examples/server-h2c.json) | 服务端作为 h2c 后端，由前置 Caddy/Nginx 终结 TLS |
| [`examples/client.json`](examples/client.json) | 单上游客户端配置 |
| [`examples/clients-multi.json`](examples/clients-multi.json) | 单进程多上游客户端配置（同时监听多个本地 SOCKS5 端口） |
| [`examples/Caddyfile.layer4`](examples/Caddyfile.layer4) | **推荐**：Caddy `layer4` 按 SNI 直透 TCP 443，充分发挥服务端 8 MiB H2 窗口 |
| [`examples/Caddyfile.http`](examples/Caddyfile.http) | Caddy HTTP 层 `reverse_proxy`（h2c 全双工，含长静默超时配置） |
| [`examples/nginx.conf`](examples/nginx.conf) | Nginx `grpc_pass` 原生 HTTP/2 全双工反代 |

## 本地可观测 JSON API

仅允许 `GET` / `HEAD`，绝不输出任何密钥明文，且不复用公网代理端口：

| 接口 | 说明 |
| --- | --- |
| `GET /healthz` | 存活状态、`mode`、`started_at`、`uptime_sec` |
| `GET /status` | Go 运行时指标；客户端展示各上游汇总、槽位状态/RTT/`snd_mss`/`pmtu`/重传/重试/黑洞/退避；服务端展示活跃流、鉴权、回落拦截统计、重放窗与 TLS 证书到期时间 |
| `GET /connections` | 当前活跃 TCP/UDP 连接明细（含实时字节数与客户端槽位号），支持 `?upstream=<name>&proto=<tcp\|udp>` 过滤 |

```sh
# 查看客户端连接池与槽位状态
curl -s http://127.0.0.1:10800/status | jq .

# 查看指定上游的活跃 TCP 连接
curl -s 'http://127.0.0.1:10800/connections?upstream=node-a&proto=tcp' | jq .

# 查看服务端健康与证书信息
curl -s http://127.0.0.1:18081/status | jq .
```
