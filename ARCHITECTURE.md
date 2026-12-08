# ARCHITECTURE — The Three-Pillar Evaluation Stack

## Pillar 1 — Multidimensional Assessment (what to measure)

### The Four-Pillar Framework

Emerged from a production deployment at MontyCloud Inc., explicitly targeting the gap binary task-completion metrics miss: the non-deterministic behavioral uncertainty of LLM-based systems.

1. **LLM** — instruction adherence, sequence correctness, safety compliance, judge scores.
2. **Memory** — storage correctness, retrieval precision, propagation efficiency.
3. **Tools** — invocation accuracy, parameter validity, error handling.
4. **Environment** — interaction fidelity, state consistency, recovery behavior.

### CLEAR

Extends the pillars with the production-critical dimensions research benchmarks ignore: **Cost, Latency, Efficacy, Assurance, Reliability**. The **0.83 vs. 0.41** correlation gap (CLEAR vs. accuracy-only, against production success) means a configuration that looks mediocre on accuracy may actually be the safest production choice — because it is cheaper, more consistent, and more recoverable.

**Build task:** a composite assessment harness that runs any agent configuration through the Four-Pillar probes and reports a **CLEAR vector** alongside the raw task success rate. **Design constraint: map each metric to an explicit release threshold before the first eval runs.**

## Pillar 2 — Predictive Failure Auditing (when it fails)

### AgentForesight — online auditing

Reframes failure diagnosis from **post-hoc attribution** (who failed, after the trajectory ended) to **online auditing**: at each step, an auditor sees only the current prefix and must decide whether to continue or **alarm at the earliest decisive error**. It trains a compact **7B auditor** on **AFTraj-2K** (coding, math, agentic trajectories) with a coarse-to-fine RL recipe — first a risk-anticipation prior at the failure boundary, then step-level localization. It outperforms GPT-4.1 and DeepSeek-V4-Pro by up to **+19.9%**, with **3× lower step-localization error**.

### The Catastrophe Model — correlated failure

Failures are **correlated, not independent**: on coding, terminal, and customer-service benchmarks, two models fail the same task about **twice as often as independence implies**. A conformal recalibration and novelty screen can forecast how often a new model will fail *together with* deployed agents — **before deployment**.

**Build tasks:**

- Integrate AgentForesight's auditing loop as a **deployment-time gate in the ExComm reliability layer (Project 4)**: when the auditor alarms at a decisive prefix, ExComm's verifier is invoked at that step rather than waiting for post-hoc correction.
- Use the catastrophe model to produce a **correlated-failure forecast** for any proposed agent team before it enters the marketplace.

## Pillar 3 — Evidence-Bounded Validation (is the signal trustworthy?)

### AgentEval — inspectable evaluation

Carries a **contract-bound assessment record** through tool execution, state capture, and report qualification — separating *what the agent did*, *what the evidence establishes*, and *whether the conclusion is supported for present use*. In controlled interventions on 48 evidence views, it exposed **36 binding faults missed by hash-only checks** — without changing agent behavior.

### pass^k — consistency

Single-run success is a weak predictor. **pass^k** evaluates whether an agent succeeds across multiple independent attempts, exposing instability one lucky run hides.

**Build task:** wrap every evaluation run in an AgentEval-style assessment record and report **pass^k over k=5 runs** — the empirically derived minimum for reliable configuration comparison. **Reject any benchmark result that cannot produce an inspectable evidence trail.**

---

Created by Nick Santiago — Founder, QUENNE Initiative
© 2026 Nick Santiago · Free to use · Copying or republishing without permission is not allowed.
