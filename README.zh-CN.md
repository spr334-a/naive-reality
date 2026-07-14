# Naive REALITY

这是一个实验性集成：底层使用 REALITY TLS，上层完整复用 Chromium/NaiveProxy
的 HTTP/2 CONNECT 网络栈。

客户端保留 Chromium 原生 ClientHello、ALPN、HTTP/2 SETTINGS、HPACK、流控、
连接池、复用、Fast Open 和 Naive padding。服务端为 Xray 增加原生 `naive`
inbound，REALITY 验证通过后由 `http2.Server.ServeConn` 接管，CONNECT 目标通过
Xray dispatcher 建立连接。

本仓库不复制两个庞大的上游源码树，而是提供可审查、可复现的补丁：

- `patches/naiveproxy/`：基于 NaiveProxy `v150.0.7871.63-1`
- `patches/xray-core/`：基于 Xray-core `v26.6.27`
- `examples/`：不含真实密钥、地址和密码的配置模板

应用方法见英文 [`README.md`](README.md)。

## v1 范围

仅支持 TCP、TLS 1.3、ALPN `h2`、单个 HTTPS 代理和 Basic auth。支持 X25519
及可选 ML-DSA-65 验证，也保留 Naive 的请求/响应 header padding、前 8 次
payload padding 和 H2 多流复用。

不支持 H3/QUIC、代理链、多个 REALITY 上游、TLS 恢复、PSK、0-RTT、HRR、
实际 ECH 和运行时换密钥。

## 安全边界和已知问题

REALITY 证书验证仅作用于精确匹配的代理连接，并绑定物理地址、SNI、公钥和
short ID；普通 HTTPS 仍使用 Chromium 原生 PKI，绝未全局关闭证书校验。

当前服务端继承了 REALITY 与 fallback 的主动探测差异。VLESS-cracker 的 7 组
TLS 探针在 3 次新鲜 ClientHello 测试中均命中。Naive padding 位于 TLS 分流
之后，无法掩盖这个差异。详情见 [`docs/SECURITY.md`](docs/SECURITY.md)。

这是概念验证，不是 Xray 或 NaiveProxy 官方发行版。

