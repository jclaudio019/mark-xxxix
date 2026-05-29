# Migration Roadmap

To safely integrate the capabilities of Mark XXXIX into Lumina OS, we recommend a phased approach. This mitigates the risk of executing untrusted or unstable monolithic code within Lumina's core loop.

## Phase A — Read-only provider experiment
**Goal:** Evaluate the quality of the OS-interaction scripts without allowing them to modify state or execute code.
- **Files likely involved:** `actions/screen_processor.py`, `actions/weather_report.py`, `actions/web_search.py`.
- **Action Items:**
  1. Create a minimal Python wrapper that imports these read-only functions.
  2. Map them to a basic MCP Server.
  3. Connect Lumina to the MCP Server and test "What is on my screen?" and simple web lookups.
- **Risks:** The functions might crash if missing OS-specific dependencies (e.g., `mss` or `pyautogui` failures).
- **Tests Needed:**
  - Validate screen capture returns a base64 string safely.
  - Validate search tools handle network timeouts.
- **Success Criteria:** Lumina can successfully "see" the screen and perform searches using the Mark XXXIX tools without crashing.

## Phase B — Controlled execution provider
**Goal:** Introduce state-modifying actions with strict approval gates managed by Lumina.
- **Files likely involved:** `actions/browser_control.py`, `actions/computer_settings.py`, `actions/desktop.py`.
- **Action Items:**
  1. Add the state-modifying tools to the MCP Server.
  2. Implement an approval UI in Lumina.
  3. Test browser navigation, typing, and basic OS controls (like adjusting volume or muting).
- **Risks:** Browser contexts might hang; OS controls might behave unpredictably across Windows vs. macOS.
- **Tests Needed:**
  - Mock approval flows in Lumina to ensure execution is blocked until confirmed.
  - Test browser timeouts and zombie processes.
- **Success Criteria:** Lumina can control the browser and basic OS settings reliably, only when explicitly approved by the user.

## Phase C — Deeper integration or extraction
**Goal:** Bring the most valuable logic (the code auto-fixing loop) into Lumina's native architecture, or build a permanent, robust MCP service.
- **Files likely involved:** `actions/code_helper.py`, `actions/dev_agent.py`.
- **Action Items:**
  1. Strip the hardcoded `google.generativeai` calls out of the `code_helper.py` retry loop.
  2. Re-implement the `stderr` capture and retry logic natively within Lumina's own agentic loops, allowing Lumina to use *any* model provider.
  3. Discard the rest of the Mark XXXIX monolith (UI, Task Queue, Gemini audio loop).
- **Risks:** The auto-fix loop might get stuck in infinite retry loops if the model hallucinates.
- **Tests Needed:**
  - Unit tests for the retry loop using mocked `subprocess` failures.
  - Integration tests generating simple Python scripts that intentionally fail.
- **Success Criteria:** Lumina natively possesses a self-healing code execution loop, fully decoupled from Mark XXXIX's original repo.