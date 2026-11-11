<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
  <img src="assets/header-light.svg" alt="Somesh Metri — Kotlin and TypeScript, offline-first apps and market tooling" width="100%">
</picture>

I write software I use every day. Mostly Kotlin on Android, mostly TypeScript on the web, and nearly always something that has to keep working when the network doesn't.

That tends to land in three places: trading tools I trust with my own money, apps for people who will never open the settings screen, and infrastructure that makes AI agents show their work instead of guessing.

## Selected work

| Project | What it is |
| :-- | :-- |
| **[PaperFolio](https://github.com/MetriSomesh/PaperFolio)** | Paper trading for NSE and BSE that survives a bad connection. 8,100 instruments ship inside the APK, Yahoo fills in live quotes when there is signal, and a daily snapshot keeps the P&amp;L honest. `Kotlin · Compose · Room · WorkManager` |
| **[commute-plus](https://github.com/MetriSomesh/commute-plus)** | Multi-modal trip planning for Bangalore, built on the real BMTC and Namma Metro GTFS feeds. Routes are computed locally by OpenTripPlanner 2, so there is no paid routing API in the loop. `Kotlin · Ktor · MapLibre` |
| **[keezy](https://github.com/MetriSomesh/keezy)** | A password manager with no server to breach. Rust core inside a Tauri v2 shell, Argon2id for the master key, AES-256-GCM for the vault, CRDT history so two offline devices can merge without a coordinator. Rotation is enforced, not suggested. `Rust · TypeScript` |
| **[SignalForge](https://github.com/MetriSomesh/SignalForge)** | Incident response over a structured event store. Every hypothesis has to cite the evidence it came from, so you get an investigation trail instead of a confident guess. `TypeScript · Postgres` |
| **[archlens](https://github.com/MetriSomesh/archlens)** | An MCP server that turns architecture notes into diagrams an agent can update and a human can read. Exports HTML, SVG or Mermaid, no API key required. `TypeScript · MCP` |

## Also built

- **[Ad-Guardian](https://github.com/MetriSomesh/Ad-Guardian)** — Kotlin accessibility service that quietly interrupts impulse checkouts and sponsored listings, written for older users who don't spot dark patterns.
- **[Aura-Vault](https://github.com/MetriSomesh/Aura-Vault)** — bullion portfolio tracker for people who own gold in grams, not tickers. Expo and React Native.
- **[YT-Layer](https://github.com/MetriSomesh/YT-Layer)** — Next.js and Prisma workspace where a YouTuber hands a cut to an editor without a spreadsheet in the middle.
- **[tailrd](https://github.com/MetriSomesh/tailrd)** — Next.js and FastAPI app that rewrites a résumé against one specific job description instead of spraying it everywhere.
- **[AutoTradeBot](https://github.com/MetriSomesh/AutoTradeBot)** — rule-based execution with an AI layer on top. It can take the trade while I'm asleep, within rules I wrote.
- **[Twitter_ML_Model](https://github.com/MetriSomesh/Twitter_ML_Model)** — an older experiment in generating tweets in my own voice. Kept for the learning, not the output.

## Right now

PaperFolio 1.0.1 was mostly debugging. The crash wasn't in the app code: Compose 1.6.7 and lifecycle 2.8.0 disagree about `LocalLifecycleOwner`, so lifecycle is pinned to 2.7.0 until the Compose BOM catches up.

Keezy is the project I keep coming back to. The hard part is making an offline merge boring enough that nobody has to think about it.

## Toolbox

| Area | Tools |
| :-- | :-- |
| **Android** | Kotlin, Jetpack Compose, Room, WorkManager, Gradle |
| **Web** | TypeScript, React, Next.js, Node, Postgres, Prisma |
| **Systems** | Rust, Tauri v2, Ktor, SQLite, Docker |
| **Data** | Python, PyTorch, scikit-learn |

---

If you want to argue about offline-first Android, market data pipelines, or audit trails for agents, email is fastest.

[X](https://x.com/SomeshMetri) · [LinkedIn](https://www.linkedin.com/in/somesh-metri-b02393208) · [someshmetri44@gmail.com](mailto:someshmetri44@gmail.com)
