---
name: codex-gpt-image-gen
description: >-
  Generate or edit images using the local OpenAI Codex CLI (`codex.cmd exec`)
  with built-in `image_gen`. Before generating, autonomously evaluates shot
  complexity (reference count, continuity constraints, first pass vs retouch)
  to pick the optimal model (`gpt-6-luna`, `gpt-6.2-sol`, `gpt-6.1-terra`,
  `gpt-6.2-astra`) and reasoning effort (`low` / `medium`) to preserve GPT
  subscription quota. Use whenever the user asks to generate, batch-create, or
  edit images via GPT CLI / Codex CLI, or produce character sheets, keyframes,
  and storyboards with local Codex `image_gen`.
---

# Codex GPT Image Generation Skill

Use this skill whenever generating or editing images through the user's local GPT / Codex CLI (`codex-cli`) so every invocation uses the fastest, most quota-efficient model and reasoning settings without wasting subscription limits.

## Core Principles

1. **Reasoning effort does NOT improve image rendering quality**: Image quality comes from the underlying `image_gen` engine, reference images (`-i`), and prompt clarity. Higher reasoning levels (`high` / `xhigh` / `max` / `ultra`) only burn subscription quota and add latency.
2. **Always default to `model_reasoning_effort="low"`**: Only bump to `"medium"` for difficult visual QA + retouch loops; **never** use `high` or above for image generation.
3. **Windows PowerShell invocation rule**: On Windows where `.ps1` execution policy blocks `codex.ps1`, always call **`codex.cmd exec`** (or `cmd /c codex exec`).
4. **Unattended runs must bypass the sandbox entirely** (learned 2026-12-10, verified on codex-cli 0.174.0): any sandboxed mode (`-s workspace-write`, and also `--approve-for-me`, which itself forces the workspace-write sandbox and conflicts with any explicit `-s`) makes every invocation run `codex-windows-sandbox-setup.exe`, popping a Windows UAC elevation prompt **every single time** — an unattended batch stalls on the first prompt and the user has to babysit clicks. Omitting `-s` does not help: the built-in default is still workspace-write. The working unattended form is `codex.cmd exec --dangerously-bypass-approvals-and-sandbox --skip-git-repo-check` — no UAC, and as a bonus Codex's in-session file copy works again (under the sandbox the internal exec helper fails with `orchestrator_helper_exit_nonzero`, the agent may claim success paths that do not exist, and the real image has to be recovered from `%USERPROFILE%\.codex\generated_images\<session>\` per §3). Keep sandboxed modes only for interactive sessions where the user is present to approve. The model routing and effort rules are unchanged.
5. **Keep terminal windows off the user's desktop** (learned 2026-12-10): when launching Codex in the user's interactive session (e.g. via a scheduled task), wrap the runner in a hidden launcher — a `wscript` VBS launcher with window style 0. PowerShell's `-WindowStyle Hidden` does NOT work when Windows Terminal is the default console app; the VBS route does.
6. **Report batch progress per image**: in a multi-shot batch, surface each finished image (path + quick QA note) as soon as it lands instead of only reporting at the end of the batch — a silent batch reads as a hung batch.

## Mandatory Step 0: Autonomous Pre-Generation Routing Decision

**NEVER hardcode one model blindly across all shots.** Before invoking `codex.cmd exec` for any single image or batch, the agent MUST first evaluate the task's visual complexity, decide the optimal `model` and `model_reasoning_effort`, and briefly state its routing choice (for batches, output a compact shot-by-shot routing table first) before starting generation:

1. **Evaluate 4 dimensions**:
   * **Reference count & multi-character interaction**: 0–1 ref (simple) vs 2+ refs interacting in one frame (hard).
   * **Continuity / negative constraints**: Does the shot require overriding a feature present in the reference image (e.g., hiding animal ears/tail from a character sheet, pulling a hood over ears, exact prop placement, avoiding garbled poster text)?
   * **Scene type**: Food macro / scenery / single-character close-up vs crowded multi-character comedy scene.
   * **Pass type**: First-pass generation vs QA retouch/fix of an existing failed image.
2. **Apply the routing rules**:
   * **Simple / pure food / scenery / style-only shots with finalized prompt** → `gpt-6-luna` + `low`
   * **Standard single-character or routine storyboard keyframes** → `gpt-6.2-sol` + `low`
   * **Multi-reference同框 (2+ refs), strict continuity overrides (e.g. hide/show ears, hood cover), or crowded multi-character action** → `gpt-6.1-terra` + `low`
   * **Visual QA retouch / fixing a failed generation** (passing failed image + reference sheet) → `gpt-6.1-terra` + `medium`
   * **Heavy fallback** (only if `gpt-6.2-sol` and `gpt-6.1-terra` both fail on complex composition) → `gpt-6.2-astra` + `low` (max `medium`)
3. **Hard ceiling**: Unless the user explicitly overrides, NEVER select `high`, `xhigh`, `max`, or `ultra` for image generation.

## Model & Reasoning Selection Matrix

Choose the model (`-m`) strictly by task difficulty:

| Scenario | Model (`-m`) | Reasoning Effort | When to Use |
| :--- | :--- | :--- | :--- |
| **Default / Batch Keyframes (Recommended)** | `gpt-6.2-sol` | `low` | Standard storyboard keyframes, character shots, and batch runs with finalized prompts. Best balance of speed, accuracy, and quota. |
| **Ultra-Quota-Saving Batch** | `gpt-6-luna` | `low` | Single-subject, food macro, scenery, or simple shots where the prompt is already fully specified. |
| **Multi-Ref Consistency & Visual QA** | `gpt-6.1-terra` | `low` (max `medium` for QA retry) | Multi-character frames (`-i ref1 -i ref2`), strict continuity edits (e.g., hiding/showing animal ears, hats/hoods), or inspecting & fixing generated frames. |
| **Heavy Fallback Only** | `gpt-6.2-astra` | `low` | Only when `gpt-6.2-sol` and `gpt-6.1-terra` repeatedly miss complex compositional instructions. |

## Execution Procedure

### 1. Prepare Paths & References
* Verify every reference image (`-i`) exists before invoking Codex.
* Prepare an explicit absolute destination path (e.g. `EP02_S01.png`) and ensure its parent directory exists.
* If running outside a Git repo (e.g. `D:\短剧制作\...`), always pass `--skip-git-repo-check`.

### 2. Command Templates (Windows PowerShell)

**Standard / Batch Generation (`gpt-6.2-sol` + `low`)**:
```powershell
codex.cmd exec `
  -m gpt-6.2-sol `
  -c 'model_reasoning_effort="low"' `
  --skip-git-repo-check `
  -s workspace-write `
  -C "<OUTPUT_DIR>" `
  -i "<REF_IMAGE_1>" `
  "使用内置 image_gen 生成 1 张 9:16 竖屏图片，严格保持参考图人物五官、发型与服装一致性。画面要求：<PROMPT>。生成后立即将最终 PNG 保存/复制到 <OUTPUT_DIR>\<FILENAME>.png，并在回复中只输出保存路径。"
```

**Multi-Reference / Continuity-Critical Edit (`gpt-6.1-terra` + `low`)**:
```powershell
codex.cmd exec `
  -m gpt-6.1-terra `
  -c 'model_reasoning_effort="low"' `
  --skip-git-repo-check `
  -s workspace-write `
  -C "<OUTPUT_DIR>" `
  -i "<REF_IMAGE_1>" `
  -i "<REF_IMAGE_2>" `
  "使用内置 image_gen 生成 1 张 9:16 竖屏图片，参考图1为<角色1>，参考图2为<角色2>。画面要求：<PROMPT>。特别注意：<关键连戏约束，如隐藏/显示兽耳、无乱码文字>。完成后保存至 <OUTPUT_DIR>\<FILENAME>.png。"
```

**Simple / Food / Scenery Shot (`gpt-6-luna` + `low`)**:
```powershell
codex.cmd exec `
  -m gpt-6-luna `
  -c 'model_reasoning_effort="low"' `
  --skip-git-repo-check `
  -s workspace-write `
  -C "<OUTPUT_DIR>" `
  -i "<STYLE_REF_IMAGE>" `
  "使用内置 image_gen 仅沿用参考图画风与光影质感生成 1 张 9:16 竖屏图片：<PROMPT>。完成后保存至 <OUTPUT_DIR>\<FILENAME>.png。"
```

> ⚠️ **`-i` is variadic and swallows a trailing prompt** (proven 2026-12-11): when the prompt string follows the `-i <image>...` list, Codex consumes it as another image path and fails with `No prompt provided` — the run looks like a proxy/network stall but never started. Either put the prompt **before** the first `-i`, or (preferred for anything long) feed it via stdin with a trailing `-` as below. Same failure family: quoting inside a `hidden.vbs` launcher mangles arguments silently — check `run.log` for `No prompt provided` before blaming the network.

**Reading Long Prompts Safely via Stdin** (avoids Windows shell quoting/length issues; also the fix for the `-i` prompt-swallowing above):
```powershell
Get-Content -Raw -Encoding UTF8 "<PROMPT_FILE.txt>" | codex.cmd exec `
  -m gpt-6.2-sol `
  -c 'model_reasoning_effort="low"' `
  --skip-git-repo-check `
  -s workspace-write `
  -C "<OUTPUT_DIR>" `
  -i "<REF_IMAGE_1>" -
```

### 3. Verification & Quality Assurance (Mandatory)
1. Confirm the target PNG file exists and is non-empty (`Test-Path` / file size check).
   * If Codex left the image only inside `%USERPROFILE%\.codex\generated_images\<session_id>\`, locate the newest generated image there and copy it to `<OUTPUT_DIR>\<FILENAME>.png`.
2. Inspect the generated PNG with `read_file` to verify:
   * Face, hair, and outfit consistency with reference sheets;
   * Continuity rules (e.g., ears/tails hidden vs visible, props intact);
   * Correct aspect ratio, zero garbled text/watermarks, and compliance rules (no unintended revealing clothing).
3. If a shot fails QA, retry once using `-m gpt-6.1-terra -c 'model_reasoning_effort="medium"'`, passing the failed frame + original reference sheet as `-i` inputs with targeted fix instructions.

### 4. Compliance & Proof Logging
When generating assets for short-drama / commercial submissions, log the shot ID, model (`gpt-6.2-sol` / `gpt-6.1-terra`), reasoning effort (`low`), reference image paths, prompt, and timestamp into the project's manifest/proof folder if one exists.

## Launcher discipline on Windows (2026-12-12)

- A `run.bat` launcher with non-ASCII (e.g. Chinese) paths can fail on encoding **with no log at all** — the job looks like it never started. Use a PowerShell `run.ps1` saved **with UTF-8 BOM** instead; PS 5.1 reads BOM-less scripts as ANSI and garbles non-ASCII literals.
- Same silent-failure family: `hidden.vbs` quoting mangling arguments, and the variadic `-i` swallowing a trailing prompt (`No prompt provided`). When a run produces nothing, read `run.log` first and check these three before blaming network/proxy/quota.
- Verify provenance before staging outputs: check mtime + this job's run log so another agent's same-day images in the shared folder are not misattributed as this job's product.

## Model availability & launch verification (2026-12-13)
- A model name present in `config.toml` is not proof it runs: `gpt-6.3-astra` was configured yet failed with "not supported when using Codex with a ChatGPT account" — read `run.log` for this before blaming proxy/network (proxy was verified healthy in that incident). Pick from the proven scheduling table above (sol low for standard single-character work).
- Never report "started" from the launch command alone: verify the launcher script file actually landed (read it back / check bytes), the scheduled task exists, and a process or log appears. A merged command can fail partway so the task was never created, or the script never written, while the job still "runs" empty.
- PowerShell execution policy can block `codex.ps1`; `cmd /c codex.cmd --version` is the reliable probe/invocation form.
- One-time scheduled-task launchers must be deleted after the run and the deletion verified; a failed delete (e.g. shell syntax error) leaves a loaded launcher behind — check, don't assume.
