<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
  <img src="assets/header-light.svg" alt="Somesh Metri — I notice everyday friction and build practical software to remove it" width="100%">
</picture>

I notice friction, then build the tool that removes it.

Most software I build starts the same way: an annoying workflow, a sketchy upload site, an AI output you can't verify, or a real-world gap nobody bothered to fix properly. I prefer **local-first tools**, **honest numbers**, and **software that works when the network doesn't**.

---

## Problems I noticed → What I built

### Everyday friction & privacy

| The problem | The solution |
| :--- | :--- |
| Compressing images, merging PDFs, or stripping EXIF/GPS metadata usually means uploading private files to ad-heavy websites. | **[localkit](https://github.com/MetriSomesh/localkit)** — 100% local, zero-upload drag-and-drop Media & PDF Toolkit for Windows and macOS. Compresses, converts, merges/splits/rotates PDFs, and losslessly strips metadata in browser memory. `JavaScript · Vite · pdf-lib · pdfjs-dist` |
| Cloud password managers create one big target to breach, and most never force you to rotate weak or reused passwords. | **[keezy](https://github.com/MetriSomesh/keezy)** — Air-gapped, zero-knowledge password manager with Argon2id + AES-256-GCM, blind-index reuse checks, enforced 30/60/90-day rotation, and offline CRDT sync across devices. `Rust · Tauri v2 · TypeScript` |
| Taking clean Minutes of Meeting during live Microsoft Teams calls pulls you out of the conversation. | **[teamsmom](https://github.com/MetriSomesh/teamsmom)** — Live Teams meeting listener bridged to Google Antigravity CLI that turns calls into clean editorial HTML MoM summaries. `Python` |
| Testing new color systems on a real webpage means editing CSS by hand over and over. | **[PaletteShift](https://github.com/MetriSomesh/PaletteShift)** — Chrome extension to preview any live website with 280 curated palettes, shuffle with Random, recolor components on Enter, and tweak roles live. `JavaScript · Chrome MV3` |

### AI that shows its work

| The problem | The solution |
| :--- | :--- |
| Most OCR/LLM extractors guess blurry fields instead of admitting uncertainty, so you can't trust the total in accounting. | **[invoice-ocr-rag-mvp](https://github.com/MetriSomesh/invoice-ocr-rag-mvp)** — Auditable invoice extraction with arithmetic checks, 11 compliance checks (GSTIN, CGST+SGST vs IGST, HSN), per-line OCR confidence, cited answers, and `null` whenever a field isn't readable. `Python · FastAPI · LangChain · Chroma · RapidOCR` |
| During incidents, AI summaries often sound confident while inventing root causes that aren't in the logs. | **[SignalForge](https://github.com/MetriSomesh/SignalForge)** — Evidence-first incident investigation over a structured event store where every hypothesis is bounded by—and must cite—the source events. `TypeScript · Postgres` |
| Reading a new codebase or explaining its architecture takes hours of bouncing between files and outdated diagrams. | **[codemap](https://github.com/MetriSomesh/codemap)** & **[archlens](https://github.com/MetriSomesh/archlens)** — `codemap` generates single-file interactive HTML onboarding maps; `archlens` turns agent architecture notes into interactive HTML/SVG/Mermaid diagrams without needing its own API key. `Python · TypeScript · MCP` |

### Real-world tools (India, markets & daily life)

| The problem | The solution |
| :--- | :--- |
| Planning a realistic Bangalore trip across bus, metro, auto, bike-taxi, and cab is fragmented across apps and paid APIs. | **[commute-plus](https://github.com/MetriSomesh/commute-plus)** — Multi-modal trip planner built on real BMTC + Namma Metro GTFS feeds and local OpenTripPlanner 2 routing, comparing real costs and multi-leg routes with zero paid APIs. `Kotlin · Ktor · MapLibre` |
| Practicing Indian stock or crypto options strategies usually requires a live broker account, API keys, or risking real money. | **[PaperFolio](https://github.com/MetriSomesh/PaperFolio)** & **[PaperDelta](https://github.com/MetriSomesh/PaperDelta)** — Offline-capable Android paper trading for 8,100 NSE/BSE instruments (FIFO P&L, daily snapshots) and live BTC options on Delta Exchange India data. `Kotlin · Jetpack Compose · Room` |
| Older smartphone users get hit with dark patterns, sponsored traps, and accidental impulse checkouts. | **[Ad-Guardian](https://github.com/MetriSomesh/Ad-Guardian)** — Kotlin accessibility service that quietly intercepts sponsored listings and impulse checkout flows. `Kotlin · Android` |
| Gold buyers track wealth in grams, not stock tickers; YouTubers hand cuts to editors in messy spreadsheets; job seekers spray generic résumés. | **[Aura-Vault](https://github.com/MetriSomesh/Aura-Vault)** (bullion tracker in grams), **[YT-Layer](https://github.com/MetriSomesh/YT-Layer)** (creator–editor handoff workspace), **[tailrd](https://github.com/MetriSomesh/tailrd)** (tailors a résumé to one specific job posting with ATS scoring). `TypeScript · Next.js · FastAPI` |

Also built **[AutoTradeBot](https://github.com/MetriSomesh/AutoTradeBot)** (rule-based + AI execution layer bound by rules I wrote) and older experiments like **[Twitter_ML_Model](https://github.com/MetriSomesh/Twitter_ML_Model)** kept for the learning.

---

## Measured, not claimed

In document AI, everyone posts an accuracy number and hides the denominator. **[invoice-ocr-rag-mvp](https://github.com/MetriSomesh/invoice-ocr-rag-mvp)** publishes both—measured on 12 real scanned till receipts (SROIE, RapidOCR, regex baseline):

| Field | Correct | Rate |
| :--- | ---: | ---: |
| Total | 12 / 12 | 100% |
| Date | 12 / 12 | 100% |
| TIN / tax ID | 11 / 11 | 100% |
| Subtotal | 9 / 9 | 100% |
| VAT | 10 / 11 | 91% |
| Invoice number | 8 / 9 | 89% |
| Vendor | 7 / 12 | 58% |
| Line items | 18 / 35 | 51% |

A field only counts when the receipt actually printed it. The vendor and line-item rates are lower because single-item receipts often have no vendor block or line-item table—exactly where guessing would look prettier and be wrong. Only **2 of 12** auto-approve; the rest are held for review on purpose. `118 tests pass, 1 skipped.`

---

## How I build

- **Start from a real annoyance.** If I wouldn't use it myself (or hand it to my family), I don't build it.
- **Local-first by default.** No cloud dependency, login wall, or upload risk unless the problem truly requires a server.
- **Show the work.** Prefer citations, audit trails, `null` over hallucination, and published benchmarks over demo polish.
- **Keep it small and finishable.** Ship the useful version, measure where it breaks, then iterate.

---

## Stack

| Area | Tools |
| :--- | :--- |
| **AI / OCR** | LangChain, Chroma, RAG & eval pipelines, Gemini, RapidOCR / ONNX, MCP |
| **Mobile** | Kotlin, Jetpack Compose, Room, WorkManager, React Native / Expo |
| **Web** | TypeScript, JavaScript, React, Next.js, Vite, Node.js, Prisma, Postgres |
| **Systems** | Rust, Tauri v2, Ktor, SQLite, Docker |
| **Data** | Python, FastAPI, PyTorch, scikit-learn |

---

Always happy to talk about practical local-first tools, verifiable AI systems, offline Android apps, or market tooling.

[X](https://x.com/SomeshMetri) · [LinkedIn](https://www.linkedin.com/in/somesh-metri-b02393208) · [someshmetri44@gmail.com](mailto:someshmetri44@gmail.com)
