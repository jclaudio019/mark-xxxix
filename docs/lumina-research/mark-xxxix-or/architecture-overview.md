# Architecture Overview: Mark XXXIX (Mark 39)

## High-Level Purpose
Mark XXXIX is a cross-platform personal AI assistant designed to bridge the gap between human intent and desktop operating systems. Its primary focus is real-time voice interaction, screen awareness, file processing, and local desktop automation (launching apps, managing files, clicking on the screen, browser automation).

## Main Entry Points
- `main.py`: The root execution script. It launches the `JarvisUI` and initializes the `JarvisLive` class which manages the real-time audio connection to the Google Gemini API.

## Runtime Architecture
The system is built as a multithreaded, monolithic Python desktop application:
- **UI Thread:** Uses `PyQt6` for the visual interface (`JarvisUI`, `HudCanvas`, `LogWidget`), running on the main thread.
- **Audio/LLM Loop:** Uses an `asyncio` event loop running in a background thread to manage the Gemini LiveConnect (`models/gemini-2.5-flash-native-audio-preview-12-2025`). It continuously streams microphone data (`sounddevice`) to Gemini and plays back the returned audio.
- **Task Queue:** A background thread (`TaskQueue` in `agent/task_queue.py`) processes long-running or multi-step agent plans to avoid blocking the main audio loop.
- **Tool Execution:** Tools are Python functions that are either executed in a thread pool executor or natively, returning text results to the LLM.

## Folder/Module Map
- `/actions/`: Contains the specific implementation for all tool capabilities (e.g., `browser_control.py`, `file_processor.py`, `computer_control.py`, `dev_agent.py`, `game_updater.py`).
- `/agent/`: Contains the task planning module (`planner.py`), the execution loop (`executor.py`), and background queue (`task_queue.py`) for multi-step tasks.
- `/config/`: Stores configuration files (e.g., `api_keys.json`).
- `/core/`: Holds core configuration and prompts (e.g., `prompt.txt`).
- `/memory/`: Handles short-term context and persistent JSON-based memory tracking (`memory_manager.py`).

## Key Classes & Functions
- `JarvisLive` (`main.py`): Manages the bidirectional WebSocket connection with Gemini, handles audio streams, and routes `tool_call` requests.
- `JarvisUI` (`ui.py`): Drives the GUI, captures text input, file drops, handles configuration overlays, and displays logs and system metrics.
- `AgentExecutor` (`agent/executor.py`): Orchestrates multi-step agent flows. Includes a retry mechanism, error analysis, and on-the-fly planning revision.
- `TaskQueue` (`agent/task_queue.py`): A simple thread-safe queue managing background agent execution.
- `create_plan` (`agent/planner.py`): Re-queries Gemini (using `flash-lite` or `flash`) to break down complex goals into a series of tool calls.

## Execution Flow (User Input to Output)
1. **Input Generation:** User speaks into the microphone (streamed via `sounddevice`) or types text/drops a file into the UI.
2. **LLM Processing:** The stream is sent to Gemini's Live API.
3. **Response/Tool Call:** Gemini responds by streaming back audio or by requesting a tool call (e.g., `open_app`, `screen_process`).
4. **Tool Dispatch:** The `JarvisLive._execute_tool` method intercepts the tool call, matches it to a function in the `/actions` directory, and runs it via `asyncio.get_event_loop().run_in_executor`.
5. **Tool Execution:** The action executes (e.g., simulating clicks via `pyautogui`, searching via `duckduckgo-search`, parsing files, taking a screenshot).
6. **Result Return:** The text result is sent back to Gemini via `send_tool_response`.
7. **Final Output:** Gemini processes the result and streams a final audio confirmation back to the user via the speakers.

## System Classification
This system is primarily a **Desktop Voice Assistant and Automation Layer**. While it has some "Agentic" routing features (`agent_task` routing and task decomposition), the architecture strongly prioritizes low-latency voice, OS-level integrations, direct action matching, and a persistent graphical widget. It leans more towards a desktop remote control than a headless autonomous cognitive agent.