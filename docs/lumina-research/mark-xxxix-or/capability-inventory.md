# Capability Inventory: Mark XXXIX (Mark 39)

| Capability | Status | Files / Modules |
| :--- | :--- | :--- |
| **Voice input** | Present | `main.py` (`JarvisLive._listen_audio`, `sounddevice` usage) |
| **Text-to-speech** | Present | `main.py` (`JarvisLive._play_audio`, uses Gemini Live audio output stream) |
| **Wake word** | Absent | None (Microphone stream is continuously active when unmuted, user directly speaks to it) |
| **Chat interface** | Present | `ui.py` (`LogWidget`, `MainWindow._build_input_row`) |
| **Local model support** | Absent | `main.py` (Hardcoded to `models/gemini-2.5-flash-native-audio-preview-12-2025`) |
| **API model support** | Present | `main.py` (Gemini API via `google-genai`), `agent/planner.py`, `actions/code_helper.py` |
| **Tool calling** | Present | `main.py` (`TOOL_DECLARATIONS`, `JarvisLive._execute_tool`), `/actions/` directory |
| **Terminal execution** | Present | `actions/code_helper.py` (`subprocess.run`), `agent/executor.py` (`_run_generated_code` execution) |
| **Browser automation** | Present | `actions/browser_control.py` (referenced via `TOOL_DECLARATIONS` in `main.py`) |
| **File operations** | Present | `actions/file_controller.py`, `actions/file_processor.py` |
| **Memory/persistence** | Partial | `memory/memory_manager.py` (Saves facts to a JSON file), `main.py` (`save_memory` tool) |
| **Planning/task decomposition** | Present | `agent/planner.py` (`create_plan`, `replan`) |
| **Agent delegation** | Present | `agent/executor.py`, `actions/dev_agent.py` |
| **Coding workflow support** | Present | `actions/code_helper.py` (Write, edit, explain, run, debug, build loop) |
| **GitHub integration** | Absent | None |
| **VS Code integration** | Partial | `actions/dev_agent.py` (Tool description explicitly mentions "opens VSCode" but implementation details aren't deep VS Code extension integrations, likely just opening the directory) |
| **Scheduling/background tasks** | Partial | `actions/reminder.py`, `agent/task_queue.py` |
| **Permissions/approval gates** | Absent | None (Agents run and execute tools immediately) |
| **Logging/observability** | Partial | `ui.py` (`LogWidget`), Python `print` statements in execution flows |
| **Tests/validation** | Absent | No dedicated test suite folder or testing framework imports discovered in root |