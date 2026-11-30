<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
  <img src="assets/header-light.svg" alt="Somesh Metri. AI systems that show their work, offline-first apps and market tooling" width="100%">
</picture>

I build systems that show their work. The hard part of applied AI isn't the demo. It is producing a number you can defend when the model is unsure, the scan is blurry, or the source document is simply wrong.

That lands in three places: document AI where an unreadable field stays `null` instead of being invented, software that has to keep working when the network doesn't, and trading tools I trust with my own money.

## Selected work

| Project | What it is |
| :-- | :-- |
| **[invoice-ocr-rag-mvp](https://github.com/MetriSomesh/invoice-ocr-rag-mvp)** | Scanned-invoice extraction you can audit. Verifies the document's own arithmetic, runs 11 compliance checks (GSTIN validation, CGST+SGST vs IGST, HSN), shows per-line OCR confidence, and leaves unreadable fields `null` rather than guessing. Answers questions with citations, or falls back to quoted source lines when there's no LLM key. Measured on 12 real receipts, see below. `FastAPI · LangChain · Chroma · RapidOCR` |
| **[PaperFolio](https://github.com/MetriSomesh/PaperFolio)** | Paper trading for NSE and BSE that survives a bad connection. 8,100 instruments ship inside the APK, Yahoo fills in live quotes when there is signal, and a daily snapshot keeps the P&amp;L honest. `Kotlin · Compose · Room · WorkManager` |
| **[keezy](https://github.com/MetriSomesh/keezy)** | A password manager with no server to breach. Rust core inside a Tauri v2 shell, Argon2id for the master key, AES-256-GCM for the vault, CRDT history so two offline devices can merge without a coordinator. Rotation is enforced, not suggested. `Rust · TypeScript` |
| **[commute-plus](https://github.com/MetriSomesh/commute-plus)** | Multi-modal trip planning for Bangalore, built on the real BMTC and Namma Metro GTFS feeds. Routes are computed locally by OpenTripPlanner 2, so there is no paid routing API in the loop. `Kotlin · Ktor · MapLibre` |
| **[SignalForge](https://github.com/MetriSomesh/SignalForge)** | Incident response over a structured event store. Every hypothesis has to cite the evidence it came from, so you get an investigation trail instead of a confident guess. `TypeScript · Postgres` |
| **[archlens](https://github.com/MetriSomesh/archlens)** | An MCP server that turns architecture notes into diagrams an agent can update and a human can read. Exports HTML, SVG or Mermaid, no API key required. `TypeScript · MCP` |

## Measured, not claimed

Invoice extraction is a field where everyone reports a number and nobody shows the denominator. So the repo publishes both, on 12 real scanned till receipts (SROIE), RapidOCR, regex only:

| Field | Correct | Rate |
| :-- | --: | --: |
| Total | 12 / 12 | 100% |
| Date | 12 / 12 | 100% |
| TIN / tax ID | 11 / 11 | 100% |
| Subtotal | 9 / 9 | 100% |
| VAT | 10 / 11 | 91% |
| Invoice number | 8 / 9 | 89% |
| Vendor | 7 / 12 | 58% |
| Line items | 18 / 35 | 51% |

A field only counts when the receipt actually printed it, so `11/11` means eleven receipts carried a TIN and all eleven were read. The vendor and line-item numbers are low because single-item till receipts have no vendor block and no line-item table. Those are exactly the cases where guessing would look better and be wrong. Only 2 of 12 reach auto-approved; the rest are held for review on purpose. The two remaining field misses are OCR misreads in the source text itself, not extraction bugs.

`118 tests pass, 1 skipped.` There's a [demo GIF and screenshots in the repo](https://github.com/MetriSomesh/invoice-ocr-rag-mvp).

## Also built

- **[Ad-Guardian](https://github.com/MetriSomesh/Ad-Guardian)**: Kotlin accessibility service that quietly interrupts impulse checkouts and sponsored listings, written for older users who don't spot dark patterns.
- **[Aura-Vault](https://github.com/MetriSomesh/Aura-Vault)**: bullion portfolio tracker for people who own gold in grams, not tickers. Expo and React Native.
- **[YT-Layer](https://github.com/MetriSomesh/YT-Layer)**: Next.js and Prisma workspace where a YouTuber hands a cut to an editor without a spreadsheet in the middle.
- **[tailrd](https://github.com/MetriSomesh/tailrd)**: Next.js and FastAPI app that rewrites a résumé against one specific job description instead of spraying it everywhere.
- **[AutoTradeBot](https://github.com/MetriSomesh/AutoTradeBot)**: rule-based execution with an AI layer on top. It can take the trade while I'm asleep, within rules I wrote.
- **[Twitter_ML_Model](https://github.com/MetriSomesh/Twitter_ML_Model)**: an older experiment in generating tweets in my own voice. Kept for the learning, not the output.

## Right now

Shipping [invoice-ocr-rag-mvp](https://github.com/MetriSomesh/invoice-ocr-rag-mvp): India GST profile as the default, layout-aware line-item parsing from OCR word boxes, and a Gemini second pass that is off by default and can only fill fields the regex missed. Next is wider country coverage and a proper eval harness so the numbers above get re-measured on every change instead of once.

Keezy is the project I keep coming back to. The hard part is making an offline merge boring enough that nobody has to think about it.

## Toolbox

| Area | Tools |
| :-- | :-- |
| **AI / LLM** | LangChain, Chroma, RAG and eval pipelines, Gemini, prompt design, OCR (RapidOCR / ONNX) |
| **Android** | Kotlin, Jetpack Compose, Room, WorkManager, Gradle |
| **Web** | TypeScript, React, Next.js, Node, Postgres, Prisma |
| **Systems** | Rust, Tauri v2, Ktor, SQLite, Docker |
| **Data** | Python, PyTorch, scikit-learn |

---

If you want to argue about audit trails for agents, document AI that refuses to guess, offline-first Android, or market data pipelines, email is fastest.

[X](https://x.com/SomeshMetri) · [LinkedIn](https://www.linkedin.com/in/somesh-metri-b02393208) · [someshmetri44@gmail.com](mailto:someshmetri44@gmail.com)
