# EVALUATION SCIENCE FOR MULTI-AGENT SYSTEMS

**The meta-layer: it decides whether the other four projects are actually working.**

Project 5 of the QUENNE agent-economy series — the ground-truth layer that keeps the entire stack honest. The first four projects build capability. This layer builds **epistemic discipline**: the ability to say, *with evidence*, whether the system is safe enough to deploy.

## The empirical case

- **A single run is not a reliable measure** of an agent configuration: rerunning the same setup changes whether the agent even finishes in **42% of configurations**, and roughly **five repeated runs** are needed to compare configurations reliably.
- The **CLEAR** framework (Cost, Latency, Efficacy, Assurance, Reliability) correlates with production success at **0.83**, versus **0.41 for accuracy-only** evals.
- Documented task costs range from **$0.10 to $5.00** among configurations with similar accuracy.

**Accuracy alone is not just incomplete; it is actively misleading.**

## The three-pillar evaluation stack

| Pillar | Question it answers | Best-in-class reference |
|---|---|---|
| **Multidimensional Assessment** | What should we measure beyond task completion? | Four-Pillar Framework (LLM, Memory, Tools, Environment) + CLEAR |
| **Predictive Failure Auditing** | When will the system fail, and can we intervene before it does? | AgentForesight (online auditing) + Catastrophe Model (correlated failure) |
| **Evidence-Bounded Validation** | Is the evaluation signal itself trustworthy? | AgentEval (contract-bound assessment records) + pass^k consistency testing |

Full detail: [ARCHITECTURE.md](ARCHITECTURE.md) · Phases: [ROADMAP.md](ROADMAP.md)

## Where Evaluation Science fits — the complete stack

| Layer | Project | Function | Evaluation Science's role |
|---|---|---|---|
| Commerce | Decentralized Marketplace | Discovery, delegation, payment | CLEAR-gated release thresholds |
| Trust | Portable Reputation | Evidence-based scoring | AgentEval evidence records feed passport evidence |
| Security | Collusion Detection | Multi-modal collusion detection | pass^k consistency as a collusion-adjacent signal |
| Correctness | ExComm | Exploration-stage error control | AgentForesight online auditing triggers step-level intervention |
| **Meta** | **Evaluation Science** | **Decides whether the stack works** | **Predicts failures, validates evidence, measures what matters** |

Without this layer, the marketplace settles payments on unvalidated outputs, the reputation layer records evidence of unknown validity, and the reliability layer intervenes too late.

## Status — honest frame

**Blueprint / concept stage.** This repository holds the complete design: the three-pillar stack, the CLEAR-gated release discipline, the AgentForesight–ExComm integration, the catastrophe-model forecaster, the AgentEval record layer with pass^k over k=5, the 8-week roadmap, and the four hard problems. No code is running yet.

---

Created by Nick Santiago — Founder, QUENNE Initiative
Powered by Muse AI
© 2026 Nick Santiago · Free to use · Copying or republishing without permission is not allowed.
