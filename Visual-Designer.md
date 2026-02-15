# Visual Designer

Web-based drag-and-drop workflow editor with AI-powered assistance.

---

## Starting the GUI

```bash
marktoflow gui                     # Start (default port 5173)
marktoflow gui --port 3000         # Custom port
marktoflow gui --open              # Open browser automatically
marktoflow gui --workflow ./path   # Open specific workflow
```

Open `http://localhost:5173` in your browser.

## System Requirements

- Node.js 18+
- Modern browser (Chrome, Firefox, Safari, Edge)
- Screen resolution: 1280x720 minimum (1920x1080 recommended)

## Interface Layout

```
+------------------+------------------------+------------------+
|                  |                        |                  |
|    Sidebar       |        Canvas          |   Properties     |
|   (Workflows     |    (Visual Editor)     |     Panel        |
|    & Tools)      |                        |                  |
+------------------+------------------------+------------------+
|                     AI Prompt Input                          |
+--------------------------------------------------------------+
```

### Left Sidebar
- **Workflows Tab** — List of all workflows
- **Tools Tab** — Draggable tools palette (Slack, GitHub, Jira, etc.)
- **Search** — Filter workflows or tools
- **New Workflow** — Create new workflow

### Canvas (Center)
- Visual node graph of your workflow
- Pan, zoom, navigate
- Select, move, connect nodes
- Mini-map for large workflows

### Properties Panel (Right)
- **Properties** — Edit selected step/workflow
- **Variables** — All variables in scope
- **History** — Execution history with logs
- **Versions** — Snapshots, comparison, restore

### AI Prompt Input (Bottom)
- Natural language commands to modify workflows
- Prompt history for quick access

### Overlay Features
- **Command Palette** — `Cmd/Ctrl + K`
- **Quick Switcher** — `Cmd/Ctrl + P`
- **Template Gallery** — Browse templates
- **Onboarding Tour** — First-time guide

## AI Providers

The GUI supports multiple AI backends:

| Provider | Authentication | Cost |
|----------|----------------|------|
| GitHub Copilot | `copilot auth` (CLI) | Existing subscription |
| Codex | CLI auth | Existing subscription |
| Claude Agent | Claude CLI (auto) | Existing subscription |
| OpenCode | CLI config | 75+ backends |
| Claude API | `ANTHROPIC_API_KEY` | Pay per use |
| Ollama | Local server | Free |

**Recommended**: Use CLI-authenticated providers to avoid extra API costs.

## Key Features

### Workflow Management
- **Auto-save** — Changes saved automatically
- **Manual save** — `Cmd/Ctrl + S`
- **Live File Sync** — Changes sync with workflow files
- **Breadcrumb navigation** for sub-workflows

### Execution
- **Run** workflows directly from the UI
- **Real-time** execution status
- **Step-by-step** debugging
- **Execution history** with logs

### Version Control
- **Snapshots** — Save versions
- **Compare** — Diff between versions
- **Restore** — Roll back to previous version

### Control Flow Nodes
Each control flow type has a unique visual design:
- **If/Else** — Purple gradient, dual output handles
- **Switch** — Purple/magenta, multiple output handles
- **For-Each** — Pink/red, iteration progress bar
- **While** — Orange, condition display with counter
- **Parallel** — Blue/cyan, branch status badges
- **Try/Catch** — Yellow/orange, three branch indicators

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Cmd/Ctrl + K` | Command palette |
| `Cmd/Ctrl + P` | Quick workflow switcher |
| `Cmd/Ctrl + S` | Save |
| `Cmd/Ctrl + Z` | Undo |
| `Cmd/Ctrl + Shift + Z` | Redo |
| `Delete/Backspace` | Delete selected |
