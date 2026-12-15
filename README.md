# Hi, I'm Xi Lin 👋

## Featured Project

### ♠️ [GTO Poker Trainer](https://github.com/xilin7388/gto-poker-trainer) — Offline-Ready No-Limit Hold'em Coach

[![Play Live Demo](https://img.shields.io/badge/Play%20Live%20Demo-Vercel-10b981?style=for-the-badge&logo=vercel&logoColor=white)](https://gto-poker-trainer-zeta.vercel.app)
[![View Code](https://img.shields.io/badge/Source%20Code-GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/xilin7388/gto-poker-trainer)

An offline-ready **6-Max & 1v1 Heads-Up GTO Poker Trainer** that runs entirely in the browser with zero backend dependencies — designed to make game-theory-optimal decision math accessible to learners.

<a href="https://gto-poker-trainer-zeta.vercel.app">
  <img src="https://raw.githubusercontent.com/xilin7388/gto-poker-trainer/main/docs/screenshots/table-view.png" alt="GTO Poker Trainer — 6-Max Table View" width="100%" />
</a>

**The Analytical Problem:**
Started by auditing a heuristic poker bot that wasn't playing sound strategy. Researched solver-calibrated equilibrium benchmarks across 31 preflop scenarios, modeled live 1,326-combo Bayesian hand-range updates and Expected Value (EV) loss grading, and redesigned the output into a plain-English coaching experience for beginners — verified with Monte Carlo simulations and 127 automated tests.

**Highlights:**
- **Solver-Calibrated Equilibrium Charts:** 31 mixed-strategy preflop matrices (169 hand classes each) calibrated against published GTO Wizard, RangeConverter, and HRC benchmarks across `20BB / 40BB / 100BB+` stack depths.
- **Bayesian Postflop & Equity Modeling:** Live 1,326-combo range updating based on opponent actions, hand-vs-range equity, range & nut advantage, board-texture c-betting, and core poker math invariants (Pot Odds, MDF, SPR, Blockers).
- **Information-Set Isolation & Exact Rules:** Unified 6-Max + 1v1 game engine with exact multiway side pots and strict hidden-card isolation so bots act only on publicly observable information.
- **Beginner-Friendly Decision UX:** Plain-English Solver Audit, interactive 13×13 range matrix, live `Explain Terms` math glossary, Bad Beat / Cooler review callouts, audio feedback cues, and preloaded **Offline Mode** for Airplane Mode play.
- **Quantitative Verification:** **127 automated tests** covering game rules, poker math invariants, Monte Carlo simulations, and end-to-end gameplay flows.

---

## Focus Areas

- **Decision Analytics & Expected Value (EV) Modeling** — evaluating choices under uncertainty and quantifying trade-offs
- **Game Theory & Bayesian Reasoning** — equilibrium strategies, conditional range updating, and probability modeling
- **Quantitative Validation** — Monte Carlo simulation and automated testing to verify model accuracy and catch logic flaws
- **Product Thinking & AI-Assisted Prototyping** — scoping real problems, auditing AI-generated systems, and translating dense math into intuitive UX
