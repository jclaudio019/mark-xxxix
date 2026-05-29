# Adapter Plan for Lumina

If Lumina decides to use components from Mark XXXIX as an external execution provider, a bridge must be built since the repo currently only runs as a standalone GUI app.

## Recommended Adapter Type: MCP (Model Context Protocol) Server
To integrate with Lumina cleanly, Mark XXXIX's `actions/` directory should be wrapped in a local **Python MCP Server**. This allows Lumina to dynamically discover the tools (browser control, code execution, OS control) without tightly coupling to Mark XXXIX's codebase.

## Proposed Lumina Interface
Lumina will act as the MCP Client. The adapter will expose the tools defined in `TOOL_DECLARATIONS` (from `main.py`).

### Request Payload Shape
Lumina sends a standard JSON-RPC request to the MCP server.
```json
{
  "jsonrpc": "2.0",
  "method": "execute_tool",
  "params": {
    "tool_name": "browser_control",
    "arguments": {
      "action": "go_to",
      "url": "https://github.com",
      "browser": "chrome"
    }
  },
  "id": 1
}
```

### Response Payload Shape
The MCP server executes the corresponding python function (e.g., `browser_control.py`) and returns:
```json
{
  "jsonrpc": "2.0",
  "result": {
    "status": "success",
    "output": "Navigated to https://github.com in chrome.",
    "media": [] // Optional screenshots or file paths
  },
  "id": 1
}
```

### Status/Error Handling
Errors during execution (e.g., PyAutoGUI fails to find a screen element) must be caught in the MCP layer and returned gracefully:
```json
{
  "jsonrpc": "2.0",
  "error": {
    "code": -32603,
    "message": "Element not found on screen.",
    "data": "Traceback..."
  },
  "id": 1
}
```

### Logging Requirements
The adapter should pipe standard out (`stdout`/`stderr`) to a rotating log file in Lumina's standard log directory, bypassing the existing `JarvisUI.LogWidget`.

### Approval/Permission Boundary
Lumina **must** implement a permissions layer *before* calling the MCP server. Because Mark XXXIX tools execute shell commands and arbitrary scripts:
1. Lumina intercepts the intent (e.g., "Delete a folder" or "Run this Python script").
2. Lumina prompts the user in its own UI.
3. Only upon approval does Lumina issue the MCP request.

### Storing Results in Memory
Outputs from the MCP tools (like scraped text, code fixes, or file paths) should be returned to Lumina, which will store them in its own vector/graph memory. The `memory_manager.py` in Mark XXXIX should be completely bypassed.

### VS Code Integration
If a tool modifies code or creates a project (e.g., `dev_agent.py`), the MCP adapter should return the absolute `project_path`. Lumina can then invoke `code <project_path>` directly from its core process, maintaining control over the user's workspace experience.