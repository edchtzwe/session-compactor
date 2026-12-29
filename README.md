# session-compactor

A portable skill that compacts a full agent session transcript into an **archivable progress record**.

Most compactors produce lossy summaries. This one keeps the signal that carried the session forward — and the reasoning that explains each turn — while discarding dead-ends entirely.

## What it produces
A single timestamped markdown file shaped like a progress record:

- **Outcome** — what was achieved.
- **Progress** — a causal chain (`tried → why it failed → lesson → what it led to next`).
- **Lessons** — reusable know-how, including *why* discarded attempts were useless.
- **Next** — ordered, actionable next steps.

## Rules
- Keep anything that advanced the session; cut dead-ends entirely.
- Archive the discard rationale — the lesson survives even when the artifact is gone.
- Paraphrase kept content to its load-bearing parts; exact error codes/strings stay verbatim; auth redacted.
- No reasoning blocks. Self-limited to 4000 tokens, never hard-truncated.

## Package layout
- `SKILL.md` — the skill and its instructions.
- `TEMPLATE.md` — the output scaffold the skill fills in.

## Installing
Follow your host agent's skill convention: place the files under `<skills-dir>/session-compactor/`, where `<skills-dir>` is whatever directory the host loads skills from.
