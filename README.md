# Hi, I'm Xi Lin 👋

## Featured Projects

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

### 🏔️ [Airbnb Trip Scout](https://github.com/xilin7388/airbnb-trip-scout) — Multi-Criteria Geospatial Lodging Optimizer

[![Methodology & Docs](https://img.shields.io/badge/Methodology%20%26%20Docs-GitHub-10b981?style=for-the-badge&logo=github&logoColor=white)](https://github.com/xilin7388/airbnb-trip-scout)
[![Decision Matrix Preview](https://img.shields.io/badge/3--Tab%20Decision%20Matrix-Preview-181717?style=for-the-badge&logo=googlesheets&logoColor=white)](https://github.com/xilin7388/airbnb-trip-scout#sample-output-3-tab-decision-matrix)

An AI-assisted **multi-criteria geospatial decision engine** for group lodging research — turning messy, unstructured vacation-rental listings across multiple date windows into a winter-routed, tax-inclusive **3-tab Decision Matrix** ranked by all-in cost per person and an independent **1–10 Fit Score**.

<a href="https://github.com/xilin7388/airbnb-trip-scout">
  <img src="https://raw.githubusercontent.com/xilin7388/airbnb-trip-scout/main/docs/screenshots/decision-matrix.png" alt="Airbnb Trip Scout — Anonymized Sample Decision Matrix" width="100%" />
</a>

**The Analytical Problem:**
Group trip planning breaks down on booking platforms because advertised guest counts hide living-room sofa beds, search cards omit 15–20% local lodging taxes, and blurred map pins obscure winter road closures. Built an end-to-end analytical workflow that parses room-by-room bed inventories and bath ratios, estimates one cached GPS point per listing for winter-checked road-network routing, normalizes all-in tax-inclusive costs, and outputs a transparent pass/fail decision matrix with instant zero-rescrape scenario pivoting.

**Highlights:**
- **Stretch-Capacity & Comfort Modeling:** Parses unstructured sleeping arrangements into structured room-by-room bed inventories, tracking solo, comfortable, and stretch (`base + 4`) capacity alongside `guests-per-bathroom` ratios and strict sofa-bed exclusion rules.
- **Geospatial Estimation & Winter Road Vetting:** Turns Airbnb's blurred map circle into one cached GPS estimate per listing, computing real road-network driving distances, travel times, compass bearings, and seasonal/winter pass closure reroutes.
- **All-In Tax-Inclusive Normalization:** Eliminates hidden-fee ranking distortions by normalizing every candidate to true checkout totals including local STR lodging taxes, ranked by all-in `$/person` across base and stretch headcounts.
- **Independent Multi-Criteria Fit Score (`1–10`):** Evaluates every listing against six weighted trip criteria (value/person, sleeping privacy, proximity/transit, bathroom ratio, amenities, and cancellation/review risk) with plain-English trade-off rationales.
- **Zero-Rescrape Scenario Pivoting:** Caches normalized listing state and coordinates locally so headcount changes (`6 → 10 → 12`), constraint tweaks, or new anchor destinations recompute the entire 3-tab matrix in seconds.
