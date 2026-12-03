# Whitecircle Halo Competition — Research & Problem Selection

Private research workspace for the **Whitecircle Halo Competition** (Dec 1–10, 2026; deadline **Dec 10, 23:59 CET / Dec 11, 04:29 IST**).

## Quick Reference

- **Official Docs:** https://whitecircle.md/halo/docs
- **Competition Branch:** https://github.com/whitecircle/halo/tree/competition
- **Participant Guide (Notion):** https://whitecircle.notion.site/Halo-Competition-Participant-Guide-426c3dbe979081339184c8e3efef870d
- **Submission Rule:** Submissions must be pushed to your own fork descending from `whitecircle/halo` (`competition` branch) via `competition/setup.sh`, with a public checkpoint/adapter, pinned recipe & seed, dataset + generator, one-command eval, HF Space or Lovable writeup, and X post.

## Judging Rubric (Post-Training `ft-*` Tracks)

- **35 pts — Objective result** on your eval + fresh items (3-seed rerun, contamination check, general regression check on instruction following / knowledge / math / tool use, 100 random training rows audit, serving efficiency re-measurement, top-5 retrain from recipe).
- **20 pts — Usefulness**
- **20 pts — Data & evals** make sense and drive the result
- **25 pts — Writeup** (no AI slop; HF Space or Lovable)

## Hard Feasibility Constraints

- **GPUs:** Hopper (H100/H200) or Blackwell (B200/B300) only. Use partner credits (Modal, Baseten, Nebius, Brev, HF).
- **Safe RL Models:** `gpt-oss-20b` (`ft-gpt-oss`), `Gemma 4 26B-A4B` (`ft-gemma`), `Ministral 3 8B` (`ft-mistral`, `rollout_adapter_sync: false`), `Qwen3` (`ft-hf`). Avoid `Qwen3.5/3.6` on Modal/HF Jobs cookbook images unless running a custom container with the `#309` backward-pass fix.
- **Known White Circle Reward Bugs:**
  - `#316`: 5 checks/sec promo rate limit with silent HTTP 200 failures (add client-side pacing).
  - `#310` / `#311`: Helper-created policies only judge assistant text, missing tool calls (cherry-pick PR `#311`).
  - `#322` / `#323`: Pooled verdicts let unchecked tool calls or whitespace-only replies score `1.0` (cherry-pick PR `#323` and gate White Circle reward behind task success).
  - Modal/HF Jobs cookbook launches use `whitehalo==1.3.0` from the image, not local checkouts—build your own container if cherry-picking fixes.

## Repo Structure

- `problem-statements.md` — Top candidate problem statements, tracks/prizes, and selection criteria
- `literature/` — Prior-art verification & arXiv notes
- `experiments/` — Experiment & ablation log template
