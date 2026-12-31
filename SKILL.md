---
name: codex-gpt-image-gen
description: >-
  Generate or edit images using the local OpenAI Codex CLI (`codex.cmd exec`)
  with built-in `image_gen`. Before generating, autonomously evaluates shot
  complexity (reference count, continuity constraints, first pass vs retouch)
  and whether a fast free edit lane (`gflow` / `nano3`) fits better, then
  picks the optimal model (`gpt-6-luna`, `gpt-6.2-sol`, `gpt-6.1-terra`,
  `gpt-6.3-astra`) and reasoning effort (`low` / `medium`) with fast-path flags
  (`--ignore-user-config`) to eliminate cold-start MCP timeouts and preserve GPT
  subscription quota. Use whenever generating, batch-creating, or editing images
  via GPT CLI / Codex CLI, or producing character sheets, keyframes, and
  storyboards with local Codex `image_gen`.
---

# Codex GPT Image Generation Skill

Use this skill whenever generating or editing images through the user's local GPT / Codex CLI (`codex-cli`) so every invocation uses the fastest, most quota-efficient model, skips unnecessary MCP/plugin cold starts, and avoids wasting subscription limits or wall-clock time.

## Core Principles

1. **Reasoning effort & outer model do NOT improve `image_gen` rendering quality**: Image quality comes from the underlying `image_gen` engine, reference images (`-i`), and prompt clarity. Heavier outer models (`gpt-6.1-terra` / `gpt-6.3-astra`) and higher reasoning levels (`high` / `xhigh` / `max` / `ultra`) only burn quota and add latency.
2. **Always default to `model_reasoning_effort="low"`**: Only bump to `"medium"` for difficult visual QA + retouch loops; **never** use `high` or above for image generation.
3. **Fast-path cold-start elimination (MANDATORY, verified on codex-cli 0.174.0)**:
   * Always pass **`--ignore-user-config`** on `codex.cmd exec`. This skips loading unrelated user MCP servers and desktop plugins from `~/.codex/config.toml` (e.g., `node_repl` with 120s timeout, `luomu-cad`, `taptap-maker`, `codex_apps` startup timeouts) while automatically keeping `$CODEX_HOME` authentication intact — saving ~40–90s per image.
   * Always start the wrapper instruction with: **`Directly call built-in image_gen now (do NOT read SKILL.md or docs first).`** This skips an unnecessary 25KB doc-read turn (~15k tokens and 15–30s saved per image).
4. **Windows PowerShell invocation & unattended sandbox bypass**:
   * On Windows where `.ps1` execution policy blocks `codex.ps1`, always call **`codex.cmd exec`** (or `cmd /c codex exec`).
   * Unattended runs must use **`--dangerously-bypass-approvals-and-sandbox --skip-git-repo-check`**: any sandboxed mode (`-s workspace-write`, `--approve-for-me`, or omitting `-s`) triggers `codex-windows-sandbox-setup.exe` UAC prompts on every call and breaks in-session file copies. Keep `-s workspace-write` only for interactive user-approved sessions.
   * **Always close stdin on unattended `codex exec` calls** (e.g. append `</dev/null`): with stdin left open, Codex waits for stdin EOF and hangs silently with ~0 CPU and no session/log output — on 2026-12-31 a fingerprint probe hung this way for nearly 3 hours before anyone noticed. Any long background Codex run also needs a completion check; never leave a launched probe unwatched.
5. **Parallelism vs. serial execution**:
   * **Independent style tests, A/B comparisons, and unrelated drafts**: launch **2–3 `codex.cmd exec` jobs in parallel**, each targeting a distinct explicit output filename (`<DEST_PATH>`). **Parallel anti-mixup rule**: never let Codex scan `%USERPROFILE%\.codex\generated_images` globally by `LastWriteTime` (parallel jobs will overwrite each other); always instruct it to copy from its own session folder, AND verify distinct MD5 hashes across all outputs afterward (recovering from `%USERPROFILE%\.codex\generated_images\<session_id>\` if any hash collides).
   * **Chained shots** (e.g., two-shot depending on freshly generated character sheets) or strict single-shot production pipelines: run **serially**.
6. **Fast-lane deflection (when NOT to use GPT `image_gen`)**:
   * For minor local edits on an already-approved frame (adding/removing one prop, adjusting skin tone, subtle relighting, minor paint-over), prefer the `gflow-cli` skill's free **`nano3`** (~20–40s, zero GPT quota) unless the user specifically asks for GPT.
   * Reserve GPT `image_gen` for new character/prop designs, multi-reference compositing, style-anchor creation, turnaround sheets, and complex compositions.
7. **Keep terminal windows off the user's desktop**: when launching Codex from a scheduled task in an interactive desktop session, wrap the runner in a hidden `wscript` VBS launcher (window style 0) rather than PowerShell `-WindowStyle Hidden`.
8. **Report batch progress per image**: surface each finished image (clickable path + concise QA note) as soon as it lands instead of staying silent until the whole batch finishes.

## Mandatory Step 0: Autonomous Pre-Generation Routing Decision

**NEVER hardcode `gpt-6.1-terra` blindly across all shots.** Before invoking `codex.cmd exec`, evaluate 4 dimensions and pick the lightest sufficient model (for batches, output a compact routing table first):

1. **Evaluate 4 dimensions**:
   * **Reference count & interaction**: 0–1 ref (simple/standard) vs 2+ refs interacting in one frame (hard).
   * **Continuity / negative overrides**: Must it strictly override a prominent element present in a reference image (e.g., hiding animal ears/tail, swapping costume/background completely)?
   * **Scene type**: Pure text-to-image / single-subject close-up / food macro / scenery vs crowded multi-character action.
   * **Pass type**: First-pass generation vs QA retouch of a failed image.
2. **Apply the routing rules**:
   * **Pure text-to-image (0 refs) with detailed prompt, simple food/scenery, or style-only shot** → `gpt-6-luna` + `low` (fastest & cheapest)
   * **Standard single-character keyframe or 1-ref continuity shot** → `gpt-6.2-sol` + `low` (default workhorse)
   * **Multi-reference compositing (2+ refs同框), strict continuity overrides, or crowded multi-character action** → `gpt-6.1-terra` + `low`
   * **Visual QA retouch / fixing a failed generation** (passing failed image + reference sheet) → `gpt-6.1-terra` + `medium`
   * **Heavy fallback** (only if `gpt-6.2-sol` and `gpt-6.1-terra` both fail on complex composition) → `gpt-6.3-astra` + `low` (max `medium`)
3. **Hard ceiling**: Unless the user explicitly overrides, NEVER select `high`, `xhigh`, `max`, or `ultra` for image generation.

## Model & Reasoning Selection Matrix

| Scenario | Model (`-m`) | Reasoning Effort | When to Use |
| :--- | :--- | :--- | :--- |
| **Pure Text-to-Image / Fast Drafts** | `gpt-6-luna` | `low` | 0-ref prompts that are already fully specified, food macro, scenery, or fast A/B style drafts. Fastest outer turnaround. |
| **Default / Single-Ref Keyframes (Recommended)** | `gpt-6.2-sol` | `low` | Standard single-character shots, 1-ref keyframes, and routine batch runs. Best balance of speed, accuracy, and quota. |
| **Multi-Ref Compositing & Strict Overrides** | `gpt-6.1-terra` | `low` (max `medium` for QA retry) | Multi-character frames (`-i ref1 -i ref2 ...`), strict continuity overrides (e.g., hiding/showing ears, redesigning composition from a ref), or visual QA fixes. |
| **Heavy Fallback Only** | `gpt-6.3-astra` | `low` | Only when `gpt-6.2-sol` and `gpt-6.1-terra` repeatedly miss complex compositional instructions. |

## Execution Procedure

### 1. Prepare Paths & References
* Verify every reference image (`-i`) exists before invoking Codex.
* Prepare an explicit absolute destination path (`<DEST_PATH>`) and ensure its parent directory exists.
* Match the project's locked aspect ratio (e.g., `16:9` widescreen or `9:16` vertical — never assume a hardcoded ratio).

### 2. Fast-Path Command Templates (Windows PowerShell)

**Recommended: Long Prompts via Stdin (`--ignore-user-config` + unattended bypass)**:
```powershell
Get-Content -Raw -Encoding UTF8 "<PROMPT_FILE.txt>" | codex.cmd exec `
  --ignore-user-config `
  -m gpt-6.2-sol `
  -c 'model_reasoning_effort="low"' `
  --dangerously-bypass-approvals-and-sandbox `
  --skip-git-repo-check `
  -C "<OUTPUT_DIR>" `
  -i "<REF_IMAGE_1>" -
```

**Prompt File Header Template (skip doc-read turn + direct save)**:
```text
Directly call built-in image_gen now (do NOT read SKILL.md or any reference docs first).
Generate 1 <ASPECT_RATIO> image and immediately copy the generated PNG from %USERPROFILE%\.codex\generated_images\<session_id>\ to:
<DEST_PATH>
Reply with only the final saved path.

<STRUCTURED_PROMPT>
```

**Quick Single-Line Pure Text-to-Image (`gpt-6-luna` + `low`)**:
```powershell
codex.cmd exec `
  --ignore-user-config `
  -m gpt-6-luna `
  -c 'model_reasoning_effort="low"' `
  --dangerously-bypass-approvals-and-sandbox `
  --skip-git-repo-check `
  -C "<OUTPUT_DIR>" `
  "Directly call built-in image_gen now (do NOT read SKILL.md first). Generate 1 <ASPECT_RATIO> image: <PROMPT>. Copy the resulting PNG to <DEST_PATH> and output only that path."
```

**Multi-Reference / Continuity-Critical Edit (`gpt-6.1-terra` + `low`)**:
```powershell
Get-Content -Raw -Encoding UTF8 "<PROMPT_FILE.txt>" | codex.cmd exec `
  --ignore-user-config `
  -m gpt-6.1-terra `
  -c 'model_reasoning_effort="low"' `
  --dangerously-bypass-approvals-and-sandbox `
  --skip-git-repo-check `
  -C "<OUTPUT_DIR>" `
  -i "<REF_IMAGE_1>" `
  -i "<REF_IMAGE_2>" -
```

### 3. Verification & Quality Assurance (Mandatory)
1. Confirm `<DEST_PATH>` exists and is non-empty (`Test-Path` / file size check).
   * If Codex left the image only inside `%USERPROFILE%\.codex\generated_images\<session_id>\`, locate that session's generated PNG and copy it to `<DEST_PATH>` directly.
   * For parallel batches, verify MD5 hashes are distinct across shots.
2. Inspect every generated PNG with `read_file` to verify:
   * Face, hair, and outfit consistency with reference sheets;
   * Continuity rules (e.g., ears/tails hidden vs visible, props intact);
   * Correct aspect ratio, zero garbled text/watermarks, and compliance rules.
3. If a shot fails QA, retry once using `-m gpt-6.1-terra -c 'model_reasoning_effort="medium"'` (with `--ignore-user-config`), passing the failed frame + original reference sheet as `-i` inputs with targeted fix instructions.

### 4. Compliance & Proof Logging
When generating assets for short-drama / commercial submissions, log the shot ID, model (`gpt-6-luna` / `gpt-6.2-sol` / `gpt-6.1-terra`), reasoning effort (`low`), reference image paths, prompt, and timestamp into the project's manifest/proof folder if one exists.

### 5. PC launch pitfalls (verified 2026-12-20)
1. **One-time schtasks launchers get swallowed without ExecutionPolicy bypass**: a scheduled task that runs `powershell -File run.ps1` without `-ExecutionPolicy Bypass` can exit in seconds with no log (hit twice on 2026-12-20, Gemini proportion card and sitcom first-3-shots). Reliable launcher line: `conhost --headless powershell -NoProfile -ExecutionPolicy Bypass -File run.ps1`. Before reporting "started", check the task's LastRun time and the run log — LastRun showing 1999 means it never triggered (root cause of a 20-minute empty wait for four character cards). Task creation alone is not proof of running. Delete the one-time launcher after the run finishes and confirm GPU VRAM is back near baseline.
2. **`codex exec` flag traps**: `-a/--ask-for-approval` is not supported by `codex exec` (exit 2). For text-writing runs in the interactive scheduled session, `--approve-for-me` **without** `-s` worked on 2026-12-20 (`gpt-6.3-astra` xhigh long-form writing); combining `--approve-for-me` with `-s workspace-write` conflicts and exits 2. This does not replace the unattended image default above (`--dangerously-bypass-approvals-and-sandbox --skip-git-repo-check`); if `--approve-for-me` starts raising sandbox-setup UAC prompts again, fall back to bypass.
3. **Verify relayed reference files by byte count before feeding**: on 2026-12-20 two reference images relayed to the PC arrived as 146-byte stubs, so a "feed both" run silently degraded to single-reference and the output was rejected. After any relay/transfer to the PC, compare each file's size against the source (and open-check where feasible) before launching generation.
4. **Bare `codex` silently no-ops — always invoke `codex.cmd` explicitly** (verified 2026-12-21): a run script that calls bare `codex` can hit the `codex.ps1` shim, which exits 0 instantly with completely empty output — no error, no log, looks like a fast success. Two Rem remA9 runs died this way and were first misdiagnosed as "Codex fails to start"; rerunning the identical brief via explicit `codex.cmd` succeeded immediately. Empty output + instant exit 0 = suspect the shim first, not the brief or Codex itself.
5. **Brief-via-stdin fallback**: if Codex reading the brief file through its own exec fails (error 1223 seen 2026-12-21), feed the full brief text via stdin instead. Never write "do not use exec" into that prompt — the image_gen tool itself must run through exec. If Codex's own copy step is blocked, recover the finished image from `~/.codex/generated_images/<session_id>/` directly.
