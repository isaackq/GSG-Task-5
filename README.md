# Comparing Node.js Core Networking Modules: `http`, `https`, and `http2`

> A concise, practical summary you can drop into a repo as `README.md` or a course submission.

---

## TL;DR

| Module | Protocol | Encryption | Multiplexing | Header Compression | Typical Use |
|---|---|---|---|---|---|
| `http` | HTTP/1.1 | ❌ | ❌ (1 request per TCP connection at a time) | ❌ | Internal services, local dev, reverse proxies/health checks when TLS is terminated elsewhere |
| `https` | HTTP/1.1 over TLS | ✅ (TLS) | ❌ | ❌ | **Public** web servers & APIs; anything needing confidentiality, integrity, authentication |
| `http2` | HTTP/2 (binary framing) | ✅ for `https` (ALPN negotiates `h2`); can run cleartext as `h2c` | ✅ (many concurrent streams on one connection) | ✅ (HPACK/QPACK) | High‑throughput/low‑latency APIs, gRPC, mobile clients; modern CDNs/load balancers |

---

## Purpose of Each Module

### `http`
- Minimal HTTP/1.1 server/client primitives.
- Focus: correctness and streaming. No TLS.
- Good for simple services, internal networks, or when a proxy/ingress does TLS for you.

### `https`
- Same API as `http` but **adds TLS** (certificates, ciphers, SNI, ALPN).
- Use when you need encryption, authentication, or compliance on the wire.
- Commonly fronted by a TLS-terminating proxy (Nginx, HAProxy, cloud LB).

### `http2`
- Implements HTTP/2: a binary, multiplexed, header‑compressed transport layer for the **same HTTP semantics** (methods, status codes).
- Can serve both HTTP/2 and **fallback to HTTP/1.1** via `allowHTTP1` when negotiated with clients.
- Enables better connection reuse, prioritization, and lower latency—especially over high‑latency networks.

---

## Key Technical Differences: HTTP/1.1 vs HTTP/2

- **Wire format**:  
  - 1.1 is text‑based; 2 is **binary frames** (DATA, HEADERS, SETTINGS…).  
- **Connections & multiplexing**:  
  - 1.1: one request in flight per TCP connection (pipelining is effectively dead).  
  - 2: **many concurrent streams over one connection**, avoiding head‑of‑line at HTTP layer.
- **Header handling**:  
  - 1.1: plain text headers sent every request.  
  - 2: **HPACK** header compression and indexing → fewer bytes on the wire.
- **Prioritization & flow control**:  
  - 2 lets clients hint priorities and both sides apply **per‑stream flow control**.
- **Server Push**:  
  - Part of H2, but widely **deprecated/disabled** in browsers/CDNs due to cache/priority issues. Don’t rely on it.
- **TLS/ALPN**:  
  - Spec doesn’t require TLS for H2, but browsers do; negotiation via **ALPN** (`h2` vs `http/1.1`).

Semantics (URLs, methods, status codes) remain the same between 1.1 and 2.

---

## When to Use Each Module (Real‑World Guidance)

- **Use `https` by default for public endpoints.**  
  Encryption/authentication is table‑stakes; terminate TLS at the app or at a proxy.
- **Use `http` only when**:  
  - You’re behind a trusted private network and **TLS is handled elsewhere** (service mesh, ingress, or LB).  
  - You need the smallest possible surface with HTTP/1.1 and no cert handling.
- **Use `http2` when**:  
  - You control both ends or target modern clients and want **better latency/throughput** (fewer connections, multiplexing).  
  - You’re implementing **gRPC** (requires HTTP/2).  
  - You want **ALPN negotiation** with graceful HTTP/1.1 fallback (`allowHTTP1: true`).

> Many production stacks run `http2`/TLS at the edge (CDN/LB) and speak plain `http` to backend pods through a zero‑trust mesh—choose what fits your infra.

---

## Minimal Server Examples

> These are intentionally tiny; real apps should add error handling, timeouts, and security hardening.

### `http` (HTTP/1.1, no TLS)
```js
const http = require('http');
http.createServer((req, res) => {
  res.writeHead(200, { 'content-type': 'text/plain' });
  res.end('hello from http\n');
}).listen(3000);
```

### `https` (HTTP/1.1 over TLS)
```js
const fs = require('fs');
const https = require('https');

const options = {
  key: fs.readFileSync('server.key'),
  cert: fs.readFileSync('server.crt'),
  // strong defaults you should consider:
  minVersion: 'TLSv1.2',
  honorCipherOrder: true,
};

https.createServer(options, (req, res) => {
  res.writeHead(200, { 'content-type': 'text/plain' });
  res.end('hello from https\n');
}).listen(300);
```

### `http2` (HTTP/2 with HTTP/1.1 fallback via ALPN)
```js
const fs = require('fs');
const http2 = require('http2');

const app = http2.createSecureServer(
  {
    key: fs.readFileSync('app.key'),
    cert: fs.readFileSync('app.crt'),
    allowHTTP1: true, // clients without H2 will still work
  },
  (req, res) => {
    // Compatibility API: req/res feel like http/https
    res.writeHead(200, { 'content-type': 'text/plain' });
    res.end('hello from http2\n');
  }
);

app.listen(3000);
```

---

## Operational Notes & Gotchas

- **Backpressure/streams:** All three modules are stream‑based; use piping and respect `res.write()` backpressure.
- **Timeouts:** Always set `request`, `headers`, and idle **timeouts** to avoid slow‑loris style issues.
- **Proxies/CDNs:** H2 at the edge doesn’t force H2 to your app—many LBs translate H2↔1.1.
- **Framework support:** Most Node frameworks work fine behind `https` (1.1). For native `http2`, prefer frameworks with first‑class H2 support or use the compatibility API.
- **Security:** Rotate certs, prefer TLS 1.2+, enable OCSP stapling if applicable, and keep OpenSSL/Node up to date.

---

## Quick Decision Guide

- Building a public API/site? → **`https`** (HTTP/1.1) is the safe default.  
- Chasing lower latency or using **gRPC**? → **`http2`** (with `allowHTTP1` fallback).  
- Inside a trusted network with TLS terminated elsewhere? → **`http`**.

---

*End of summary.*
