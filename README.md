# Naive REALITY

Experimental integration of Chromium/NaiveProxy HTTP/2 CONNECT with Xray
REALITY TLS.

The client keeps Chromium's native ClientHello generation and HTTP/2 stack.
Only the TLS layer is extended with REALITY authentication and certificate
verification. After TLS 1.3 negotiates `h2`, Chromium's native CONNECT, HPACK,
flow control, connection pooling, multiplexing, Fast Open, and Naive padding
remain in use.

The server adds a native `naive` inbound to Xray. An authenticated REALITY
connection is handed to `http2.Server.ServeConn`; CONNECT destinations are
opened through Xray's dispatcher.

This repository contains reviewable patch series rather than copies of the two
large upstream source trees.

## Versions

- Client: NaiveProxy `v150.0.7871.63-1` (`3ba967e`)
- Server: Xray-core `v26.6.27` (`45cf2898`)
- Transport: TCP, TLS 1.3, ALPN `h2`

## Apply the patches

```sh
git clone https://github.com/klzgrad/naiveproxy.git
cd naiveproxy
git checkout v150.0.7871.63-1
git am /path/to/naive-reality/patches/naiveproxy/*.patch
```

```sh
git clone https://github.com/XTLS/Xray-core.git
cd Xray-core
git checkout v26.6.27
git am /path/to/naive-reality/patches/xray-core/*.patch
```

Build using each upstream project's normal toolchain. Example configurations
are in [`examples/`](examples/).

## v1 scope

Supported:

- one HTTPS proxy
- TCP/TLS 1.3/H2
- Basic proxy authentication
- X25519 REALITY authentication
- optional ML-DSA-65 verification
- Naive request/response header padding and the first eight payload paddings
- multiple CONNECT streams over one TLS/H2 connection

Not supported:

- QUIC/H3
- proxy chains or multiple REALITY upstreams
- TLS resumption, PSK, 0-RTT, HRR, or actual ECH
- unauthenticated operation or runtime key reload

## Security boundary

REALITY verification is scoped to the exact proxy origin and binds the
physical address, SNI, REALITY public key, and short ID. Other HTTPS traffic
continues through Chromium's normal PKI verification. The implementation does
not globally disable certificate verification.

## Known active-probing weakness

The current server inherits a distinguishable REALITY/fallback TLS behavior.
The public VLESS-cracker seven-probe test matched in three consecutive fresh
ClientHello rounds. Naive HTTP/2 and payload padding happen after this decision
and therefore do not hide the TLS-layer differential. See
[`docs/SECURITY.md`](docs/SECURITY.md).

## Status

This is an experimental proof of concept, not an upstream Xray or NaiveProxy
release. See [`docs/TESTING.md`](docs/TESTING.md) for the verification performed.

中文说明见 [`README.zh-CN.md`](README.zh-CN.md).

## Licensing

The patches modify code from NaiveProxy, Chromium/BoringSSL, Xray-core, and
REALITY. The corresponding upstream licenses continue to apply. Vendored
REALITY license files are included inside the server patch.

