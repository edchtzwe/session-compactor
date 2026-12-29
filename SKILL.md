TRIGGER: !session-compactor, session-compactor, /session-compactor, !compact
# Skill: /session-compactor — Archivable Session Record

## 1. Overview & Triggers
- **Trigger:** `!session-compactor`, `session-compactor`, `/session-compactor`, `!compact`, or an explicit request to compact the current session into an archive record.
- **Core Principle:** Distill the full session transcript into one archivable markdown record that preserves the *signal that carried the session forward*, and the *reasoning that explains each turn*. Nothing else.

## 2. The Selection Rule — Evolution Model
Think evolution. We once had a tail; it was useless to us, so it was cut. We had small brains and big muscles; they didn't help, so they were discarded. But we still know *why* we discarded them, and *how* we learned they were useless.

Apply this to the transcript:

- **Keep** anything that advanced the session — a tool result, webfetch body, or curl response that moved progress forward.
- **Cut** exploratory or failed content that contributed nothing — dead-ends that went nowhere and led nowhere are discarded entirely.
- **But archive the discard rationale.** What we tried, why it failed, and what we learned — that lesson survives even though the artifact is gone.

Test each piece with one question: *would the next step have been different without this bit?* If no, cut it. If yes, keep it — paraphrased to its load-bearing parts.

## 3. The Causal Chain
The record is a story of cause and effect, not a summary. Each failed attempt is captured as:

**what we tried → why it failed → the lesson → what that led to next.**

Example:

- Tried POSTing to the iframe payment form → failed (cross-origin rejection) → lesson: don't fight the form, drive it → so we drove it over CDP with the stealth browser → sent card details → submit → transaction complete.

The discarded attempt's *content* is gone; its *trajectory* is preserved, because that trajectory explains the next move.

## 4. Content Fidelity Rules
- **Paraphrase, don't paste.** Kept output is restated down to its load-bearing parts, not reproduced verbatim.
- For a `curl -X POST`, keep the URL, the headers (auth redacted), and only the body fields that produced the answer. Drop noise like `timestamp` or `browserType` — unless that field is genuinely the reason the answer was found (e.g. `authType`, `authCode`).
- **Exact error codes/strings survive verbatim.** An HTTP `403`, a specific error string, the selector that didn't match — these are the most reusable part of a failure. Paraphrase the surrounding narrative, but quote the exact failure signal.
- **Redact secrets.** Never write credentials, tokens, keys, or auth values. Note their presence (`auth redacted`) without their value.

## 5. Hard Exclusions
- **No reasoning blocks.** The record holds outcomes, lessons, progress, and next steps only. The model's internal reasoning is never written.
- **No dead-end artifacts.** The discarded attempt's content is gone; only its lesson survives.

## 6. Token Limit
- Target a self-imposed ceiling of **4000 tokens**. This is a limit, not a truncation — write densely and stop naturally at or under the ceiling. Never cut mid-thought; if a section would exceed the budget, compress its wording rather than truncating it.

## 7. Output Convention
1. Resolve the project/workspace root — check `cwd` first, crawl upward only on a miss.
2. Ensure `session-records/` exists at that root (`mkdir -p session-records`).
3. Write the record **only** to a new markdown file:
   `session-records/YYYYMMDDHHMMSS_<very-short-desc>.md`
   - `YYYYMMDDHHMMSS` = local datetime at write time (e.g. `20261229193000`)
   - `<very-short-desc>` = 2–4 kebab-case words from the session goal (e.g. `session-compactor-skill`)
4. **Reply with the path only.** One short line confirming the written path. Never paste the record body into chat. The youngest timestamped file is always the next session's pickup point.

## 8. Output Template
Use the structure in `TEMPLATE.md` (same headings, same order). Fill each section densely; keep the whole record scannable.

## 9. Installing This Skill
This skill is portable. When installing it into a host agent, follow that host's own skill convention:

- Place the files at `<skills-dir>/session-compactor/SKILL.md` and `<skills-dir>/session-compactor/TEMPLATE.md`, where `<skills-dir>` is whatever directory the host agent loads skills from.
- The skill folder is self-contained: `SKILL.md` (these instructions) and `TEMPLATE.md` (the output scaffold).
- Do not rename the folder; keep the trigger word aligned with the folder name.
