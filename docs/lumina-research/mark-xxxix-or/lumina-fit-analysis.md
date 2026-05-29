# Lumina Fit Analysis

## Core Recommendation
**Use as a source of components to extract / external execution provider.**

This repo should **not** be used as a foundation for Lumina OS. The architecture of Mark XXXIX is a monolithic, tightly-coupled desktop application built heavily around PyQt6 and the Gemini Live API. Since Lumina aims to be a high-level cognitive orchestrator, adopting this as a foundation would result in Lumina inheriting an inflexible UI and a hardcoded provider dependency (Gemini).

However, Mark XXXIX has strong implementations of specialized tools (e.g., local execution, browser automation, desktop control) which align perfectly with Lumina's goal of delegating execution to specialized runtimes.

## What does this repo do better than current Lumina?
- **Real-time Voice & Streaming:** Deeply integrates `sounddevice` with Gemini's Live API for sub-second, bi-directional voice interaction.
- **Desktop Automation:** Has excellent, raw implementations of desktop-level scripts (`pyautogui` for mouse/keyboard, window management, screen processing).
- **Task Execution Loops:** `code_helper.py` has a solid retry/build loop that attempts to compile, catches errors via `stderr`, and feeds them back into the LLM for fixes up to 3 times.

## What does current Lumina already do better?
- **Provider & Model Selection:** Lumina is meant to route across multiple providers; Mark XXXIX is heavily hardcoded to Gemini flash versions.
- **High-level Orchestration & State:** Lumina owns project continuity and project state. Mark XXXIX only has a rudimentary JSON file (`memory_manager.py`) for simple facts.
- **Modularity:** Lumina is decoupled. Mark XXXIX tightly weaves the UI thread, async LLM callbacks, and blocking tool executions into a single process.

## What overlaps with Lumina?
- **Task Planning:** Both attempt to decompose goals. Mark XXXIX has `agent/planner.py` which breaks prompts into JSON tool call sequences. Lumina should override or own this step, rather than letting Mark XXXIX do the high-level planning.
- **Memory:** Mark XXXIX has `save_memory`. Lumina's memory policy should handle this instead.

## What should Lumina stop building if this repo is adopted?
If Lumina wraps Mark XXXIX as an external execution provider, Lumina should stop building:
- Local browser automation (e.g., Playwright scripts for general browsing).
- Local screen capture / vision analysis.
- Basic computer control (typing, clicking, hotkeys).
- "Auto-fixing" code execution loops.

## What should Lumina still own even if this repo is adopted?
- All state, memory, and user context.
- High-level project routing.
- Approval gates. Mark XXXIX executes `subprocess.run` directly; Lumina must control the approval of sensitive OS actions.
- Any tool calling that requires external APIs or services (aside from the delegated desktop tasks).

## What would be risky to depend on?
- **Hardcoded Gemini API:** It uses `google-genai` and specific model strings directly inside the agent/planner logic.
- **Security / Permissions:** The repo blindly executes generated Python code using `subprocess.run` (see `agent/executor.py` -> `_run_generated_code`). It lacks sandboxing.
- **Monolithic UI:** The UI is deeply tied to the execution layer. Extracting the pure runtime without launching the PyQt6 UI requires refactoring.