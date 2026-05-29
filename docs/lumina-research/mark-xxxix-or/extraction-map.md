# Extraction Map: Mark XXXIX (Mark 39)

## High-value extraction candidates
Components Lumina may want to internalize later to avoid dealing with the external UI/Monolith.

1. **Code Retry & Build Loop**
   - **Path:** `actions/code_helper.py` (`_build`, `_fix_code`, `_run_file`)
   - **Purpose:** Compiles code, captures `stderr`, and feeds it back to the LLM to generate fixes.
   - **Dependencies:** `subprocess`, `google.generativeai` (hardcoded).
   - **Extraction Difficulty:** Medium. Needs to be decoupled from the Gemini SDK so Lumina can use any LLM provider.
   - **Strategic Value to Lumina:** High. Self-healing local execution is a core feature for coding agents.

2. **Screen Analysis & OS Capture**
   - **Path:** `actions/screen_processor.py` (assumed based on tools) / `actions/code_helper.py` (`_take_screenshot`)
   - **Purpose:** Captures the screen via `pyautogui` / `mss` for LLM vision analysis.
   - **Dependencies:** `pyautogui`, `opencv-python`, `mss`.
   - **Extraction Difficulty:** Low. Pure Python utility functions.
   - **Strategic Value to Lumina:** High. Gives Lumina eyes on the desktop without needing a heavy framework.

## Adapter candidates
Components Lumina should call externally (e.g., via CLI or MCP) rather than copy directly.

1. **Browser Control Automation**
   - **Path:** `actions/browser_control.py`
   - **Purpose:** Deeply interacts with web browsers using Playwright.
   - **Dependencies:** `playwright`.
   - **Extraction Difficulty:** High. Browser contexts and async loops can be tricky to merge into Lumina's main process.
   - **Strategic Value to Lumina:** Medium. Better to run this as a sandboxed or separate MCP provider that Lumina calls.

2. **Desktop System Controls**
   - **Path:** `actions/computer_settings.py`, `actions/desktop.py`, `actions/computer_control.py`
   - **Purpose:** Adjusts brightness, volume, moves mouse, handles windows via `pyautogui`, `pygetwindow`, `psutil`.
   - **Dependencies:** OS-specific libraries, `pycaw`, `win10toast`.
   - **Extraction Difficulty:** High. Cross-platform OS bindings are messy and prone to breaking.
   - **Strategic Value to Lumina:** High. Wrapping this into an MCP service allows Lumina to control the OS safely and modularly.

## Reference-only patterns
Ideas worth copying conceptually, but not code.

1. **Real-time Voice Loop**
   - **Path:** `main.py` (`JarvisLive` class)
   - **Purpose:** Demonstrates how to handle continuous audio streaming to Google's Live API via `sounddevice` and `asyncio` queues.
   - **Dependencies:** `sounddevice`, `google-genai`.
   - **Extraction Difficulty:** N/A
   - **Strategic Value to Lumina:** High conceptual value for when Lumina implements a native voice interface.

2. **File Processing Dispatcher**
   - **Path:** `actions/file_processor.py` (tool declaration in `main.py`)
   - **Purpose:** A massive tool prompt that lists extensive actions based on file type (image: compress, pdf: summarize, csv: filter).
   - **Dependencies:** N/A
   - **Extraction Difficulty:** N/A
   - **Strategic Value to Lumina:** Good reference for how to prompt LLMs to handle generic file uploads dynamically.

## Ignore
Parts that are not relevant to Lumina OS.

1. **PyQt6 UI Layer**
   - **Path:** `ui.py`
   - **Purpose:** Renders the glowing Jarvis face, HUD, system metrics, and handles text inputs via a PyQt6 window.
   - **Why Ignore:** Lumina is building its own orchestrator/interface, and this UI is deeply entangled with global state.

2. **Monolithic Task Queue / Agent Loop**
   - **Path:** `agent/executor.py`, `agent/planner.py`, `agent/task_queue.py`
   - **Purpose:** Hardcoded loops for generating plans with Gemini and executing them sequentially in a thread.
   - **Why Ignore:** Lumina is a cognitive orchestrator and will own planning, routing, and task decomposition itself. This agent implementation is too simplistic and hardcoded to Gemini.

3. **Memory Manager**
   - **Path:** `memory/memory_manager.py`
   - **Purpose:** Simple JSON key-value store for user preferences.
   - **Why Ignore:** Lumina will implement a far more robust, vector-based or graph-based memory policy.