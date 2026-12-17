# Timur Tugarin · `FrizenSQD`

**Full-Stack, AI Engineering & AppSec Engineer**  
TypeScript · React · Next.js · Python (FastAPI) · Go · PostgreSQL · Local LLMs / RAG · OWASP AppSec · Remote

[Live Interactive Portfolio (RU / EN)](https://frizensqd.github.io/portfolio-suite/timur/) · [All 8 Showcase Apps](https://frizensqd.github.io/portfolio-suite/) · [AmpWave 26 Live](https://frizensqd.github.io/ampwave-26/) · [SubWatch Local Live](https://frizensqd.github.io/subwatch-local/)

---

## Interactive Live Web Demos (Bilingual RU / EN)

Every application below runs directly in the browser on sample data with full Russian and English interfaces, automated test suites, and zero backend lock-in.

| Preview | Application | What You Can Test Live |
| :---: | :--- | :--- |
| [<img src="https://frizensqd.github.io/portfolio-suite/covers/sentinel-lab_cover_en.png" width="260" alt="SentinelLab">](https://frizensqd.github.io/portfolio-suite/sentinel-lab/?lang=en) | **[SentinelLab](https://frizensqd.github.io/portfolio-suite/sentinel-lab/?lang=en)**<br>`AppSec · AI Security · Android MASVS` | Real browser SAST + Shannon-entropy secret scanner across 6 scenarios (FastAPI IDOR, RAG LLM01, Android WebView, CI/CD, SQLi/SSRF, 152-FZ), patch diff to 0 Critical/High, FIRST CVSS 3.1 calculator, STRIDE radar, and **SARIF 2.1.0** export. |
| [<img src="https://frizensqd.github.io/portfolio-suite/covers/kore-ai_cover_en.png" width="260" alt="KoreAI">](https://frizensqd.github.io/portfolio-suite/kore-ai/?lang=en) | **[KoreAI](https://frizensqd.github.io/portfolio-suite/kore-ai/?lang=en)**<br>`Local RAG · RBAC · Guardrails` | Zero-egress PDF/Markdown search (BM25 Exact vs Hybrid semantic vectors), expandable Ranking Inspector, live RBAC role filtering, Prompt Injection guardrails with Audit Log, and optional local Ollama hookup. |
| [<img src="https://frizensqd.github.io/portfolio-suite/covers/aether-core_cover_en.png" width="260" alt="Aether Core Pro">](https://frizensqd.github.io/portfolio-suite/aether-core/?lang=en) | **[Aether Core Pro](https://frizensqd.github.io/portfolio-suite/aether-core/?lang=en)**<br>`Engineering Configurator` | Workstation builder checking 15 real-time hardware rules (ATX 3.1 spikes, thermals, clearance), interactive X-Ray airflow/thermal map with clickable nodes, A vs B build compare, conflict auto-fix, `#cfg=` share URL, and MD/JSON export. |
| [<img src="https://frizensqd.github.io/portfolio-suite/covers/kore-studio_cover_en.png" width="260" alt="Kore Studio">](https://frizensqd.github.io/portfolio-suite/kore-studio/?lang=en) | **[Kore Studio](https://frizensqd.github.io/portfolio-suite/kore-studio/?lang=en)**<br>`Three.js GLSL · Proposal & CRM` | Interactive studio website with 3 custom Three.js GLSL shader modes, modular scope estimator with Markdown proposal export, and a 5-stage Drag-and-Drop CRM pipeline with Recharts weighted revenue forecast. |
| [<img src="https://frizensqd.github.io/portfolio-suite/covers/nord-roast_cover_en.png" width="260" alt="NordRoast">](https://frizensqd.github.io/portfolio-suite/nord-roast/?lang=en) | **[NordRoast](https://frizensqd.github.io/portfolio-suite/nord-roast/?lang=en)**<br>`Telegram Mini App` | Coffee pre-order TMA with a real-time layered cup recipe builder (ml / caffeine / kcal), promo codes, loyalty balance, vector SVG pickup QR tracker, and a live desktop Telegram SDK + Web Crypto HMAC-SHA256 inspector. |

---

## Featured Open-Source Engineering

### Live Standalone Web Apps (Zero-Dependency TypeScript)
- **[ampwave-26](https://github.com/FrizenSQD/ampwave-26)** ([Launch Live](https://frizensqd.github.io/ampwave-26/)) — Classic Winamp 2.x audio player reimagined in zero-dependency TypeScript with Web Audio 10-band EQ, 60fps Canvas visualizers, and procedural synth tracks.
- **[subwatch-local](https://github.com/FrizenSQD/subwatch-local)** ([Launch Live](https://frizensqd.github.io/subwatch-local/)) — Privacy-first offline subscription tracker PWA with multi-currency FX, SVG analytics, billing calendar, and RFC 5545 `.ics` export.

### Security, AI Tooling & Systems
- **[mirage-vpn](https://github.com/FrizenSQD/mirage-vpn)** (`Go` · `Android`) — Post-quantum (`X25519` + `ML-KEM-768`) traffic-morphing VPN protocol with cooperative desync and native Android client.
- **[ctxpack](https://github.com/FrizenSQD/ctxpack)** (`Python`) — Repository context packer for AI coding agents with AST skeleton compression, token chunking, and automatic secret redaction.
- **[tokencost-guard](https://github.com/FrizenSQD/tokencost-guard)** (`Go`) — Zero-dependency budget-enforcing LLM reverse proxy, token cost estimator, and embedded web dashboard.
- **[envshield-audit](https://github.com/FrizenSQD/envshield-audit)** (`Java 21`) — Secret leak scanner (Shannon entropy + SARIF 2.1.0), typed `.env` validator, and AES-256-GCM `.env.vault`.
- **[promptvault-cli](https://github.com/FrizenSQD/promptvault-cli)** (`Rust`) — Zero-dependency CLI for versioning, diffing, token-estimating, and rendering AI prompts locally.
- **[commander-26](https://github.com/FrizenSQD/commander-26)** (`C++23`) · **[netpulse-probe](https://github.com/FrizenSQD/netpulse-probe)** (`C17`) · **[lan-vault-drop](https://github.com/FrizenSQD/lan-vault-drop)** (`.NET 11`) · **[focus-tab-ai](https://github.com/FrizenSQD/focus-tab-ai)** (`Chrome MV3`)

---

## Core Focus & Stack

- **SaaS & Web Products:** TypeScript, React, Next.js, Tailwind CSS, Python (FastAPI), Go, Node.js, PostgreSQL, Redis, Docker, Nginx — API contract, RBAC, webhooks/idempotency, CI/CD, and logging agreed upfront.
- **Self-Hosted AI & RAG:** Local LLMs (`Ollama`, `llama.cpp`, `vLLM`), hybrid document retrieval (`Qdrant`, BM25), egress isolation, ACL-scoped retrieval, and prompt-injection guardrails.
- **AppSec & Mobile Security:** OWASP Top 10:2025, ASVS 5.0.0, Android MASVS 2.x (`MobSF`, `JADX`, `Apktool`, `Frida`, `mitmproxy`), SAST/SCA pipelines (`Semgrep`, `Trivy`, `Gitleaks`), STRIDE threat modeling, and compliance documentation.

> B.S. in Information Security (SPbPU, 2022) · AppSec Engineer at KonturLab (2023–2026) · Remote only.  
> Demo apps run client-side on sample data — no real orders, payments, or external telemetry.
