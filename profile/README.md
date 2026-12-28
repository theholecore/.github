<p align="center">
  <img src="https://raw.githubusercontent.com/theholecore/gozar/production/.github/assets/banner.png" alt="Gozar Control Plane" width="49%">
  <img src="https://raw.githubusercontent.com/theholecore/thehole/production/.github/assets/banner.png" alt="thehole Proxy Core" width="49%">
</p>

<h1 align="center">theholecore</h1>

<p align="center">
  <strong>Memory-Safe Rust Proxy Infrastructure — <a href="https://github.com/theholecore/gozar">Gozar</a> Control Plane &amp; <a href="https://github.com/theholecore/thehole">thehole</a> Proxy Core</strong>
</p>

<p align="center">
  <a href="https://github.com/theholecore/gozar/releases/latest">
    <img src="https://img.shields.io/github/v/release/theholecore/gozar?style=flat-square&color=007BB5&label=gozar" alt="Gozar Release">
  </a>
  <a href="https://github.com/theholecore/thehole/releases/latest">
    <img src="https://img.shields.io/github/v/release/theholecore/thehole?style=flat-square&color=007BB5&label=thehole" alt="thehole Release">
  </a>
  <a href="https://www.rust-lang.org">
    <img src="https://img.shields.io/badge/rust-edition%202024-F08700?style=flat-square&logo=rust&logoColor=white" alt="Rust Edition 2024">
  </a>
  <img src="https://img.shields.io/badge/license-AGPL--3.0-6E6E6E?style=flat-square" alt="AGPL-3.0">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/theholecore/gozar/production/.github/assets/showcase.png" alt="Gozar Interface Showcase" width="880">
</p>

---

## Repositories

| Repository | Role | Highlights |
| :--- | :--- | :--- |
| **[theholecore/gozar](https://github.com/theholecore/gozar)** | Control Plane &amp; Web UI | Multi-node fleet management, node-scoped Ledger Routing &amp; Outbounds, HWID &amp; traffic history, bilingual FA/EN RTL portal, Passkey/TOTP, offline Monaco IDE, optional Cloudflare Worker WSS ingress |
| **[theholecore/thehole](https://github.com/theholecore/thehole)** | Universal Proxy Core | Zero-alloc Rust slab relay, `THEHOLE_LEDGER` crash-safe SQLite enforcement, isolated XTLS REALITY worker, XHTTP Split-IP (`xhttp-pair`), Hysteria 1/2, TUIC v5, AnyTLS, WireGuard, MASQUE, FinalMask |

---

## Architecture

```mermaid
flowchart LR
    U["Clients &amp; Public Portal"] -->|"HTTPS /sub &amp; /portal"| P["Gozar Control Plane"]
    U -->|"REALITY / XHTTP / Hy2 / WSS"| E["thehole Edge Nodes + gozar-agent"]
    CF["Cloudflare Worker (optional)"] -->|"Authenticated Origin TLS"| E
    P <-->|"Lease Sync &amp; Ledger Snapshots"| E
    E --- LD[("THEHOLE_LEDGER (SQLite)")]
```

---

## Quick Links

- **Gozar Releases:** [theholecore/gozar/releases](https://github.com/theholecore/gozar/releases)
- **thehole Releases:** [theholecore/thehole/releases](https://github.com/theholecore/thehole/releases)
- **Engineering Roadmap:** [docs/roadmap/README.md](https://github.com/theholecore/gozar/blob/production/docs/roadmap/README.md)
- **Security Advisories:** [Gozar](https://github.com/theholecore/gozar/security/advisories/new) · [thehole](https://github.com/theholecore/thehole/security/advisories/new)

---

<div dir="rtl">

### درباره `theholecore`

سازمان **`theholecore`** میزبان رسمی پنل مدیریت [**گذر (`Gozar`)**](https://github.com/theholecore/gozar) و هسته پراکسی [**`thehole`**](https://github.com/theholecore/thehole) است — زیرساخت خودمیزبان، memory-safe و مبتنی بر **Rust (Edition 2024)** با تمرکز بر حسابداری ضدکرش (`THEHOLE_LEDGER`)، مدیریت ناوگان چندنودی، روتینگ یکپارچه با اسکوپ نود و رابط دوزبانه فارسی/انگلیسی (RTL).

</div>
