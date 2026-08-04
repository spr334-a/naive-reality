# Naive REALITY

这是一个实验性集成：底层使用 REALITY TLS，上层完整复用 Chromium/NaiveProxy
的 HTTP/2 CONNECT 网络栈。

客户端保留 Chromium 原生 ClientHello、ALPN、HTTP/2 SETTINGS、HPACK、流控、
连接池、复用、Fast Open 和 Naive padding。服务端为 Xray 增加原生 `naive`
inbound，REALITY 验证通过后由 `http2.Server.ServeConn` 接管，CONNECT 目标通过
Xray dispatcher 建立连接。

> [!IMPORTANT]
> 当前 Release 只有源码补丁、配置示例和校验文件，没有预编译的 `naive.exe`
> 或 `xray`。目前必须基于下列精确版本应用补丁并自行编译；完整魔改源码仓库
> 和二进制 Release 后续再做。

## 支持的版本

| 组件 | 基线版本 |
| --- | --- |
| 客户端 | NaiveProxy `v150.0.7871.63-1`，上游提交 `3ba967e` |
| 服务端 | Xray-core `v26.6.27`，上游提交 `45cf2898` |
| 传输 | TCP、TLS 1.3、ALPN 必须精确为 `h2` |

补丁不是永久跨版本补丁。其他 NaiveProxy/Chromium 或 Xray 版本可能需要手工
移植，即便 `git am` 成功，也必须重新编译并做协议测试。

## 数据路径与配置关系

```text
应用程序
  -> SOCKS5 127.0.0.1:1080
  -> naive 客户端连接 reality.address
  -> 使用 reality.serverName 作为 SNI 并完成 REALITY 认证
  -> TLS 1.3 / ALPN h2
  -> Chromium 原生 HTTP/2 CONNECT + Basic auth
  -> Xray 原生 naive inbound
  -> Xray dispatcher / 路由 / 出站
  -> 目标网站
```

- `reality.address`：客户端实际连接的公网地址和端口，可以是 IP，也可以是域名。
- `proxy` 的主机名必须等于 `reality.serverName`。
- 该域名必须出现在服务端 `serverNames` 中。
- 服务端 `dest` 是 fallback/伪装目标，应支持该 SNI、TLS 1.3 和 H2。
- NAT VPS 可以使用非 443 公网映射端口，只需把该端口写入客户端 `address`。
- 服务端应启用 `maxTimeDiff`（示例为 60000 毫秒）；native Naive 入站在省略时也会采用该值，避免抓获的 REALITY ClientHello 被无限期重放。

## 从补丁编译

### 1. 下载补丁仓库

```sh
git clone https://github.com/spr334-a/naive-reality.git
```

也可以从
[`naive-v150.0.7871.63-1-xray-v26.6.27-r1`](https://github.com/spr334-a/naive-reality/releases/tag/naive-v150.0.7871.63-1-xray-v26.6.27-r1)
下载 ZIP、两份独立 patch 和 `SHA256SUMS.txt`。

### 2. 编译 Linux amd64 服务端

安装 Git 和 Go 1.26：

```sh
git clone --branch v26.6.27 --depth 1 https://github.com/XTLS/Xray-core.git
cd Xray-core
git am ../naive-reality/patches/xray-core/0001-feat-add-native-Naive-H2-REALITY-inbound.patch
go test ./proxy/naive ./infra/conf
CGO_ENABLED=0 go build -o xray -trimpath -buildvcs=false \
  -gcflags="all=-l=4" \
  -ldflags="-X github.com/xtls/xray-core/core.build=naive-reality-r1 -s -w -buildid=" \
  -v ./main
./xray version
```

### 3. 编译 Windows x64 客户端

Chromium 编译比较吃磁盘、内存和时间。需要 Windows 10/11 x64、Visual Studio
2022 Build Tools（桌面 C++ 与 Windows SDK）、Git、Python 3 和 Ninja。以下命令
在 Git Bash 中运行：

```sh
git clone --branch v150.0.7871.63-1 --depth 1 https://github.com/klzgrad/naiveproxy.git
cd naiveproxy
git am ../naive-reality/patches/naiveproxy/0001-feat-add-REALITY-TLS-for-Naive-H2.patch
cd src
EXTRA_FLAGS='target_cpu="x64"' ./get-clang.sh
EXTRA_FLAGS='target_cpu="x64"' ./build.sh
../tests/basic.sh out/Release/naive
```

输出文件是 `src/out/Release/naive.exe`。工具链细节以 NaiveProxy 上游
[`build.yml`](https://github.com/klzgrad/naiveproxy/blob/master/.github/workflows/build.yml)
为准。

Linux 客户端需要 `ninja-build`、`pkg-config`、`ccache`、`bubblewrap`，然后在
`src` 目录运行 `./get-clang.sh` 和 `./build.sh`，输出为
`src/out/Release/naive`。

## 服务端安装与启动

### 1. 生成密钥

```sh
./xray x25519
openssl rand -hex 8
```

把 Xray 输出的 `PrivateKey` 写入服务端 `privateKey`；当前 Xray 输出中的
`Password` 是对应公钥，写入客户端 `publicKey`。`openssl` 输出作为双方一致的
`shortId`。

可选 ML-DSA-65：

```sh
./xray mldsa65
```

把 Seed 写入服务端 `mldsa65Seed`，Verify 写入客户端 `mldsa65Verify`。不使用
时两边都不要填写这些字段。

### 2. 配置服务端

复制 [`examples/server.json`](examples/server.json)，替换所有占位符。至少配置
一个 Basic 账户，`realitySettings.alpn` 必须精确为 `["h2"]`。

```sh
cp examples/server.json server.json
./xray run -test -config server.json
./xray run -config server.json
```

示例使用 `freedom` 出站。所有认证成功的 CONNECT 目标都会进入 Xray 正常
dispatcher，因此可以按标准 Xray 配置修改路由和出站。

### 3. systemd 独立服务

建议作为 sidecar 与 3x-ui 共存，不要直接替换面板管理的 Xray core，除非确认
该面板版本能保存新增的 `naive` 配置结构。

```sh
sudo useradd --system --home /nonexistent --shell /usr/sbin/nologin xray-naive
sudo install -m 0755 ./xray /usr/local/bin/xray-naive
sudo mkdir -p /etc/xray-naive
sudo install -m 0600 server.json /etc/xray-naive/config.json
sudo chown xray-naive:xray-naive /etc/xray-naive/config.json
sudo setcap cap_net_bind_service=+ep /usr/local/bin/xray-naive
```

只有内部监听端口低于 1024 时才需要 `setcap`。

创建 `/etc/systemd/system/xray-naive.service`：

```ini
[Unit]
Description=Xray native Naive H2 over REALITY
After=network-online.target
Wants=network-online.target

[Service]
User=xray-naive
ExecStart=/usr/local/bin/xray-naive run -config /etc/xray-naive/config.json
Restart=on-failure
RestartSec=3
LimitNOFILE=1048576
AmbientCapabilities=CAP_NET_BIND_SERVICE
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
NoNewPrivileges=true

[Install]
WantedBy=multi-user.target
```

启动并看日志：

```sh
sudo /usr/local/bin/xray-naive run -test -config /etc/xray-naive/config.json
sudo systemctl daemon-reload
sudo systemctl enable --now xray-naive
sudo systemctl status xray-naive
journalctl -u xray-naive -f
```

Alpine/OpenRC 使用相同二进制和配置路径，service 的 command 为
`/usr/local/bin/xray-naive`，参数为
`run -config /etc/xray-naive/config.json`。

## 客户端安装与启动

复制 [`examples/client.json`](examples/client.json)，填写服务端对应的 Basic
账户、公钥、short ID 和 SNI，并把 `address` 写成实际公网地址与映射端口。

Windows 前台启动：

```powershell
.\naive.exe .\client.json
```

Windows 隐藏后台启动：

```powershell
Start-Process -FilePath .\naive.exe -ArgumentList .\client.json `
  -WindowStyle Hidden `
  -RedirectStandardOutput .\naive.stdout.log `
  -RedirectStandardError .\naive.stderr.log
```

停止客户端：

```powershell
Get-Process naive | Stop-Process
```

Linux/macOS：

```sh
./naive ./client.json
```

应用程序代理设置为 SOCKS5 `127.0.0.1:1080`。建议启用远程 DNS，例如 curl
使用 `socks5h`，避免本地 DNS 泄漏。

## 连通性验证

Windows：

```powershell
curl.exe --socks5-hostname 127.0.0.1:1080 https://example.com/ -I
Get-NetTCPConnection -LocalPort 1080 -State Listen
```

Linux/macOS：

```sh
curl --proxy socks5h://127.0.0.1:1080 https://example.com/ -I
```

服务端：

```sh
ss -lntp | grep '<inbound-port>'
journalctl -u xray-naive --since '10 minutes ago'
```

HTTP 请求成功表示 SOCKS→CONNECT 路径正常。确认 TLS 1.3、ALPN `h2` 和两条
CONNECT 是否复用同一连接，需要 Chromium NetLog 或受控抓包。NetLog、TLS
key log 和 pcap 可能包含认证信息，脱敏前不要公开上传。

## NAT 和非 443 端口

假设公网 TCP `24443` 映射到服务器内部 `24443`，服务端 inbound 监听
`24443`，客户端只修改物理地址：

```json
"address": "server-public-address:24443"
```

`proxy` 和 `serverName` 仍然使用伪装域名和 443，不要改成 NAT IP。Xray 对
REALITY 监听非 443 端口可能给出警告，但端口映射本身不影响协议。

## 常见问题

| 现象 | 检查内容 |
| --- | --- |
| 客户端拒绝启动 | 只能配置一个 HTTPS proxy；proxy 主机必须等于 `serverName`；Basic 账户及 REALITY 字段不能为空。 |
| 连接拒绝或超时 | 公网 TCP 映射、防火墙、inbound 监听地址和客户端 `address`。 |
| `ERR_PROXY_CERTIFICATE_INVALID` | 公私钥是否配对、short ID、SNI、系统时间，以及流量是否到达正确的 REALITY listener。 |
| ALPN 协商失败 | 服务端 `alpn` 必须精确为 `["h2"]`；伪装站应支持 TLS 1.3/H2。 |
| HTTP 407/认证失败 | 双方 Basic `user`、`pass` 必须完全一致。 |
| CONNECT 成功但无法出站 | 检查 Xray 路由和出站；Naive inbound 使用 Xray dispatcher。 |
| 使用一段时间后卡住 | 检查 NAT idle timeout 和 Naive `tunnel-timeout`，不要滥用 `insecure-concurrency`。 |

## v1 范围

支持 TCP、TLS 1.3、H2、单个 HTTPS 代理、Basic auth、X25519、可选
ML-DSA-65、Naive header/payload padding、Fast Open 和 H2 多流复用。

不支持 H3/QUIC、代理链、多个 REALITY 上游、TLS 恢复、PSK、0-RTT、HRR、
实际 ECH、无认证模式和运行时换密钥。

## 安全边界与已知问题

REALITY 证书验证仅作用于精确匹配的代理连接，并绑定物理地址、SNI、公钥和
short ID；普通 HTTPS 仍使用 Chromium 原生 PKI，绝未全局关闭证书校验。

当前服务端继承了 REALITY 与 fallback 的主动探测差异。VLESS-cracker 的 7 组
TLS 探针在 3 次新鲜 ClientHello 测试中均命中。Naive padding 位于 TLS 分流
之后，无法掩盖这个差异。详情见 [`docs/SECURITY.md`](docs/SECURITY.md)。

这是概念验证，不是 Xray 或 NaiveProxy 官方发行版。测试范围见
[`docs/TESTING.md`](docs/TESTING.md)。
