# Candidate Problem Statements

Shortlisted from `reports/Halo post training ideas expanded.md` (Dec 2, 2026).

## Top Candidates

### 1. Honest by Construction (F1 — Top Overall Bet)
- **Core Idea:** Post-train `gpt-oss-20b` (`ft-gpt-oss`, `grpo/environmental`) on a transactional support/ops simulator (tau2-style order/refund DB or ThinkingBox port) so the agent's final completion claim always matches the actual database state—never claiming "done" when the DB disagrees.
- **Why It Wins:**
  - False completion claims are 45–48% of failures in tau2-bench and 75.8% in AppWorld; LLM judges score ≤ 0.65 AUROC at catching them (`arXiv 2606.09863`).
  - Reward is verifiable from DB state (survives 3-seed reruns and fresh judge-generated orders).
  - Maps directly to White Circle's own "false success" policy.
  - **Research payload:** Does a White Circle policy penalty stop false claims or teach *disguised* hedged closings? Compare `pass@k` vs `pass^k`, plus a state-querying checker sub-agent.
- **Prizes in Reach:** `ft-gpt-oss`, White Circle, Modal/Baseten, Nebius, Lovable.
- **Main Risk:** 1 visible competitor (`halo-honest-mcp` on Inkling/Nemotron for silent MCP failures); differentiate via transactional DB state, `gpt-oss-20b`, and the disguise ablation.

### 2. Calibrated Gatekeeper (F2 — Best Research + New Format Bet)
- **Core Idea:** Train a Jev-style typed `{allow | ask | block}` control decider (`Qwen3-8B`, SFT + online GRPO with Brier + accuracy reward) whose probabilities are calibrated (ECE / Brier on fresh items).
- **Research Payload:** Test silent coverage collapse under abstention rewards (`arXiv 2608.00301`) and pass-rate forecasting before rollout.
- **Prizes in Reach:** `ft-hf`, Nebius, Baseten, Lovable.
- **Main Risk:** Weaker White Circle best-use fit unless paired with trajectory scoring.

### 3. India Trust Stack / OTP-Never (F6 — Best Low-Crowding White Circle Alternative)
- **Core Idea:** Train `gpt-oss-20b` or `Qwen3-8B` on Indian payments/services safety (UPI/OTP refusal under Hindi/Hinglish/script-switched persuasion).
- **Research Payload:** Script & code-switch invariance in safety decisions.
- **Prizes in Reach:** `ft-gpt-oss` or `ft-hf`, White Circle, Lovable.
- **Main Risk:** Need to verify White Circle's baseline performance on Hinglish/Devanagari on Day 1.

### 4. Idle Phones as Graders / Prefill Farm (F3 — Surprise / Mobile Brief Bet)
- **Core Idea:** Use idle phones/browsers to *grade* RL rollouts (prefill is 51–73x faster than decode on mobile) rather than generate them.
- **Prizes in Reach:** `ft-hf`, Modal, Lovable / HF Space.
- **Main Risk:** High systems plumbing risk in an 8-day sprint; weaker on the 35 objective points.

## Decision Checklist Before Locking In
- [ ] Verify ThinkingBox / tau2-bench license & Halo `grpo/environmental` compatibility (if choosing F1).
- [ ] Read full PDFs (not just abstracts) of the 2–3 closest 2026 arXiv papers for the chosen problem.
- [ ] Confirm White Circle API key & test PR `#311` + `#323` on known-bad tool-call trajectories on Day 1.
- [ ] Design the synthetic item generator first (needed for fresh-item eval & contamination check).
