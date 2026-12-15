# Hi, I'm Xi Lin 👋

I build practical, interactive web apps and AI-assisted developer workflows.

---

## Featured Project

### ♠️ [GTO Poker Trainer](https://github.com/xilin7388/gto-poker-trainer) — Offline-Ready No-Limit Hold'em Coach

[![Play Live Demo](https://img.shields.io/badge/Play%20Live%20Demo-Vercel-10b981?style=for-the-badge&logo=vercel&logoColor=white)](https://gto-poker-trainer-zeta.vercel.app)
[![View Code](https://img.shields.io/badge/Source%20Code-GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/xilin7388/gto-poker-trainer)

An offline-first **6-Max Ring & 1v1 Heads-Up GTO Poker Trainer** built in **TypeScript, React 19, Vite, and Tailwind CSS** — running 100% client-side in the browser with zero backend or API dependencies.

<a href="https://gto-poker-trainer-zeta.vercel.app">
  <img src="https://raw.githubusercontent.com/xilin7388/gto-poker-trainer/main/docs/screenshots/table-view.png" alt="GTO Poker Trainer — 6-Max Table View" width="100%" />
</a>

**Highlights:**
- **Pure-TypeScript Poker & GTO Engine:** Unified 6-Max + 1v1 rules engine with exact multiway side pots, strict `PublicGameView` information-set isolation (zero hidden-card leakage), and a ~4.87M evals/sec bitmask hand evaluator.
- **31 Solver-Calibrated Preflop Matrices:** 169-hand mixed-strategy charts calibrated against published GTO Wizard, RangeConverter, and HRC equilibrium benchmarks across `20BB / 40BB / 100BB+` stack depths.
- **Bayesian Postflop Engine:** 1,326-combo `Float32Array` range tracker, live hand-vs-range equity & range/nut advantage, board-texture c-bet solver, and exact poker math invariants (Pot Odds, MDF, SPR, Blockers).
- **Beginner-Friendly Coaching UX:** Plain-English Solver Audit, interactive 13×13 range matrix, live `Explain Terms` math glossary, Bad Beat / Cooler review callouts, Web Audio cues, and auto-preloaded **Offline PWA** support for Airplane Mode.
- **Verified Quality:** **127 automated tests** (82 unit + Monte Carlo simulation tests & 45 opaque-box E2E tests) via Vitest.

---

## Core Tech Stack

`TypeScript` · `React` · `Vite` · `Tailwind CSS` · `Vitest` · `PWA / Service Workers` · `Web Audio API` · `Node.js`
