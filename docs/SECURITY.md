# Security notes

## Certificate verification isolation

The client does not disable Chromium certificate verification globally.
REALITY verification is enabled only for the configured HTTPS proxy origin and
physical REALITY endpoint. A REALITY socket fails closed on certificate,
identity, SNI, ALPN, TLS version, HRR, or ECH mismatch. Non-REALITY HTTPS
connections continue to use Chromium's standard PKI path.

## Active probing

The server currently inherits an observable difference between an
authenticated REALITY path and the fallback destination. Replaying a fresh,
valid ClientHello and comparing malformed TLS-record responses against the same
ClientHello with a randomized legacy Session ID matched the public
VLESS-cracker signature in three consecutive rounds:

```text
A (valid Session ID):  timeout, alert, alert, alert, alert, alert, alert
B (random Session ID): timeout, timeout, timeout, alert, alert, timeout, alert
```

This is a TLS-layer active-probing issue. HTTP/2 multiplexing and Naive payload
padding occur later and cannot conceal it. Normalizing this fixed signature may
reduce detection reliability, but making an external fallback TLS server and
the authenticated REALITY state machine indistinguishable for arbitrary active
inputs is a substantially harder problem.

Do not describe this proof of concept as resistant to all active probing.

## Sensitive diagnostics

Chromium NetLog, TLS key logs, packet captures, runtime configuration, and
deployment scripts can contain credentials, keys, addresses, or authorization
headers. Do not attach them to public issues without redaction.

