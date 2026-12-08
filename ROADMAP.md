# IMPLEMENTATION ROADMAP

| Phase | Weeks | Deliverable | Anchor |
|---|---|---|---|
| **1. Four-Pillar + CLEAR harness** | 1–2 | Composite assessment runner for any agent config; outputs CLEAR vector + Four-Pillar probe results | Four-Pillar Framework; CLEAR metrics |
| **2. pass^k consistency module** | 3 | k=5 repeated-run consistency report per configuration; flag configs with >20% finish-rate variance | "Agents are systems" reliability findings |
| **3. AgentForesight auditing gate** | 4–5 | Online failure auditor integrated into ExComm's execution loop; alarm triggers step-level verifier intervention | AgentForesight-7B + AFTraj-2K |
| **4. Correlated-failure forecaster** | 6 | Pre-deployment catastrophe-model screen for agent teams; outputs co-failure probability vs. independence baseline | Catastrophe Model |
| **5. Evidence-bounded record layer** | 7 | AgentEval-style assessment records attached to every run; binding-fault detection on evidence views | AgentEval |
| **6. End-to-end validation** | 8 | Run the marketplace orchestrator (Project 1) through the full stack; demonstrate that a configuration passing accuracy-only **fails** CLEAR/pass^k, and that AgentForesight catches the decisive error before ExComm's post-hoc verifier would | Full stack |

---

## The hard problems

1. **The configuration explosion** — "Agents are systems, not models": information provided, time budget, model choice, and verification tooling *interact* (additional time helps only when the agent has sufficient information or a capable model). Evaluating every combination is infeasible. Use a **sparse experimental design** identifying the dominant configuration axes per task family — not a full factorial sweep.
2. **The correlation blind spot** — most benchmarks assume independent failures; the catastrophe model shows this is wrong by **2×** on real benchmarks. Averaging per-model scores without measuring joint failure systematically underestimates deployment risk. The forecaster must output a **correlated-failure matrix**, not just per-model marginals.
3. **The calibration requirement** — if a benchmark uses an LLM judge or user simulation, calibration must be validated, or the signal is of unknown reliability regardless of rubric precision. Report **Krippendorff's α (or ICC)** alongside every judge-based metric. *"Cohen's κ outside its structural assumptions is a silent validity failure."*
4. **The "verification tooling" gap** — prompting an agent to verify its answer has little effect; providing a **dedicated verification tool** changes behavior substantially. Desired reliability behaviors must be enabled at the system level, not requested through prompting. The harness treats **tool access as a first-class configuration variable**, not a fixed constant.

---

Created by Nick Santiago — Founder, QUENNE Initiative
© 2026 Nick Santiago · Free to use · Copying or republishing without permission is not allowed.
