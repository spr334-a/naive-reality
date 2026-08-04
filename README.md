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

> [!IMPORTANT]
> The current release contains source patches and examples, not prebuilt
> executables. Build the client and server from the exact upstream baselines
> below. Full patched-source repositories and binary releases are planned.

中文安装与使用说明见 [`README.zh-CN.md`](README.zh-CN.md).

## Supported baseline

| Component | Version | Upstream |
| --- | --- | --- |
| Client | NaiveProxy `v150.0.7871.63-1` (`3ba967e`) | `klzgrad/naiveproxy` |
| Server | Xray-core `v26.6.27` (`45cf2898`) | `XTLS/Xray-core` |
| Wire protocol | TCP, TLS 1.3, ALPN exactly `h2` | H3/QUIC is not supported |

The patches may need manual rebasing on any other version. A clean `git am`
does not replace a full build and protocol test.

## How the addresses fit together

```text
Application -> SOCKS 127.0.0.1:1080 -> naive client
  -> TCP to reality.address
  -> SNI reality.serverName + REALITY authentication
  -> TLS 1.3 / ALPN h2
  -> Chromium HTTP/2 CONNECT + Basic auth
  -> Xray native naive inbound
  -> Xray dispatcher/routing/outbound
  -> destination
```

`reality.address` is the physical public address reached by the client. The
hostname in `proxy` must equal `reality.serverName`; the same name must appear
in the server's `serverNames`, and the cover `dest` must be suitable for that
SNI. NAT installations may use a public mapped port other than 443 as long as
it is forwarded to the Xray inbound port.

Keep `maxTimeDiff` enabled on the server (the example uses 60000 milliseconds).
The native Naive inbound applies that value when it is omitted so a captured
REALITY ClientHello cannot be replayed indefinitely.

## Build from source patches

### 1. Get the patch repository

```sh
git clone https://github.com/spr334-a/naive-reality.git
```

You can also download the four verified assets from the
[latest prerelease](https://github.com/spr334-a/naive-reality/releases/tag/naive-v150.0.7871.63-1-xray-v26.6.27-r1)
and verify them with `SHA256SUMS.txt`.

### 2. Build the Xray server (Linux amd64)

Install Git and Go 1.26, then:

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

### 3. Build the Naive client (Windows x64)

The Chromium build is resource intensive. Use Windows 10/11 x64, Visual Studio
2022 Build Tools with Desktop C++, a Windows SDK, Git, Python 3, and Ninja.
Run the commands below from Git Bash:

```sh
git clone --branch v150.0.7871.63-1 --depth 1 https://github.com/klzgrad/naiveproxy.git
cd naiveproxy
git am ../naive-reality/patches/naiveproxy/0001-feat-add-REALITY-TLS-for-Naive-H2.patch
cd src
EXTRA_FLAGS='target_cpu="x64"' ./get-clang.sh
EXTRA_FLAGS='target_cpu="x64"' ./build.sh
../tests/basic.sh out/Release/naive
```

The result is `src/out/Release/naive.exe`. The upstream
[`build.yml`](https://github.com/klzgrad/naiveproxy/blob/master/.github/workflows/build.yml)
is the authoritative toolchain reference.

For a Linux client, install `ninja-build`, `pkg-config`, `ccache`, and
`bubblewrap`, then run `./get-clang.sh` and `./build.sh` in `src`; the result is
`src/out/Release/naive`.

## Server setup

### 1. Generate identities

Generate the X25519 pair on the patched server binary:

```sh
./xray x25519
```

Put `PrivateKey` in the server configuration and `Password` (the public key
printed by current Xray versions) in the client's `publicKey`. Generate an
8-byte short ID:

```sh
openssl rand -hex 8
```

Optional ML-DSA-65:

```sh
./xray mldsa65
```

Put its seed in server `mldsa65Seed` and its verify key in client
`mldsa65Verify`. Leave both fields absent to use X25519-only authentication.

### 2. Configure Xray

Copy [`examples/server.json`](examples/server.json) and replace every
placeholder. At least one Basic account is required. The REALITY ALPN list must
be exactly `["h2"]`.

```sh
cp examples/server.json server.json
./xray run -test -config server.json
./xray run -config server.json
```

The example uses the `freedom` outbound. Change Xray routing and outbounds as
needed; every authenticated CONNECT destination enters the normal Xray
dispatcher.

### 3. Install as a dedicated systemd service

Running this build beside 3x-ui is recommended. Do not replace the panel's
managed Xray binary unless that panel version is known to accept the added
configuration schema.

```sh
sudo useradd --system --home /nonexistent --shell /usr/sbin/nologin xray-naive
sudo install -m 0755 ./xray /usr/local/bin/xray-naive
sudo mkdir -p /etc/xray-naive
sudo install -m 0600 server.json /etc/xray-naive/config.json
sudo chown xray-naive:xray-naive /etc/xray-naive/config.json
sudo setcap cap_net_bind_service=+ep /usr/local/bin/xray-naive
```

`setcap` is only required when the private listen port is below 1024.

Create `/etc/systemd/system/xray-naive.service`:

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

Then validate and start it:

```sh
sudo /usr/local/bin/xray-naive run -test -config /etc/xray-naive/config.json
sudo systemctl daemon-reload
sudo systemctl enable --now xray-naive
sudo systemctl status xray-naive
journalctl -u xray-naive -f
```

On Alpine/OpenRC, use the same binary and configuration paths with an
`openrc-run` service whose command is `/usr/local/bin/xray-naive` and arguments
are `run -config /etc/xray-naive/config.json`.

## Client setup

Copy [`examples/client.json`](examples/client.json), set the same Basic account,
public key, short ID and SNI as the server, and set `address` to the public
host/IP and mapped TCP port.

Windows foreground start:

```powershell
.\naive.exe .\client.json
```

Windows hidden/background start:

```powershell
Start-Process -FilePath .\naive.exe -ArgumentList .\client.json `
  -WindowStyle Hidden `
  -RedirectStandardOutput .\naive.stdout.log `
  -RedirectStandardError .\naive.stderr.log
```

Stop it with:

```powershell
Get-Process naive | Stop-Process
```

Linux/macOS foreground start:

```sh
./naive ./client.json
```

Configure applications to use SOCKS5 `127.0.0.1:1080`. Use remote DNS (for
example, `socks5h` in curl) to avoid local DNS leakage.

## Verify the connection

Windows:

```powershell
curl.exe --socks5-hostname 127.0.0.1:1080 https://example.com/ -I
Get-NetTCPConnection -LocalPort 1080 -State Listen
```

Linux/macOS:

```sh
curl --proxy socks5h://127.0.0.1:1080 https://example.com/ -I
```

Server:

```sh
ss -lntp | grep '<inbound-port>'
journalctl -u xray-naive --since '10 minutes ago'
```

A successful HTTP request confirms the SOCKS-to-CONNECT path. Confirming TLS
1.3, ALPN `h2`, and H2 connection reuse requires NetLog or a controlled packet
capture. NetLog and TLS key logs contain sensitive material and must not be
published without redaction.

## NAT and non-443 ports

REALITY can listen on a non-443 port, although Xray may warn about it. For a NAT
server, map one public TCP port to the same private inbound port and use that
public port only in client `reality.address`:

```json
"address": "server-public-address:24443"
```

Keep `proxy` and `serverName` as the cover DNS name and port 443. Do not replace
them with the NAT IP.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Client refuses to start | `proxy` must be one HTTPS proxy; its host must equal `serverName`; credentials and all REALITY fields are mandatory. |
| Connection refused/timeout | Public TCP mapping, host firewall, inbound listen address, and `reality.address`. |
| `ERR_PROXY_CERTIFICATE_INVALID` | Public/private key pair, short ID, SNI, clock, and whether the request reached the intended REALITY listener. |
| ALPN negotiation failure | Server `alpn` must be exactly `["h2"]`; the cover site must support TLS 1.3/H2. |
| HTTP 407/failed auth | Basic `user` and `pass` must match on both sides. |
| CONNECT succeeds but has no egress | Inspect Xray routing/outbounds; Naive destinations use the Xray dispatcher. |
| Works briefly, then stalls | Check NAT idle timeouts and Naive `tunnel-timeout`; avoid excessive `insecure-concurrency`. |

## v1 scope

Supported:

- one HTTPS proxy
- TCP/TLS 1.3/H2
- Basic proxy authentication
- X25519 REALITY authentication and optional ML-DSA-65 verification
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

This is an experimental proof of concept, not an upstream Xray or NaiveProxy
release. See [`docs/TESTING.md`](docs/TESTING.md) for the verification performed.

## Licensing

The patches modify code from NaiveProxy, Chromium/BoringSSL, Xray-core, and
REALITY. The corresponding upstream licenses continue to apply. Vendored
REALITY license files are included inside the server patch.
