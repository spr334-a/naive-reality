# Verification

The implementation was tested with a Windows x64 client and a Linux amd64
Xray server.

- NaiveProxy `150.0.7871.63` built successfully with Chromium's toolchain.
- Xray-core `26.6.27` built successfully for Linux amd64.
- Native Naive inbound unit tests cover configuration validation, Basic auth,
  authority validation, dispatcher errors, Fast Open, padding, half-close, and
  multiple HTTP/2 CONNECT streams.
- A live request completed through:
  `curl -> local SOCKS -> REALITY TLS 1.3/h2 -> native Naive inbound -> Xray dispatcher -> origin`.
- Two concurrent CONNECT requests shared one TLS/H2 connection.
- Variant-1 payload padding was negotiated and exercised.
- Invalid short IDs reached the cover path and did not fall back to normal PKI
  on the client.
- Optional ML-DSA-65 completed a live TLS 1.3/H2 handshake.
- Three fresh VLESS-cracker-compatible active-probe rounds reproduced the
  current REALITY/fallback differential documented in `SECURITY.md`.

No private deployment configuration, packet capture, NetLog, credential, or
prebuilt binary is included in this repository.

