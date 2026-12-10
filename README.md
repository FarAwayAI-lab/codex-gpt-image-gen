# codex-gpt-image-gen

An agent skill for generating and editing images through the local OpenAI Codex CLI's built-in `image_gen` — without wasting GPT subscription quota.

## What it does

- **Per-shot model routing**: before each generation the agent scores the shot (reference count, continuity constraints, scene type, first pass vs retouch) and picks the cheapest model that can hold it — `gpt-6-luna` for simple/scenery, `gpt-6.2-sol` for standard keyframes, `gpt-6.1-terra` for multi-reference and continuity-critical work, `gpt-6.2-astra` only as a heavy fallback.
- **Effort discipline**: reasoning effort stays at `low` (`medium` only for QA retouch) — effort does not improve image rendering, it only burns quota.
- **Unattended-run rules** (learned the hard way): no sandbox flag (it triggers a UAC prompt on every invocation), hidden launcher so no terminal windows pop up on the user's desktop, long prompts fed via stdin from files.
- **QA loop**: verify the file landed, inspect it against the references, one targeted retouch retry with terra + medium.
- **Per-image progress reporting** in batches, plus shot/model/prompt logging for production proof trails.

See `SKILL.md` for the full procedure.
