# Paper Graph — Infinite Canvas

A single-file, dependency-free research paper organizer. An infinite canvas where
you create nodes for papers, files, and ideas; connect them with labeled edges;
and keep everything autosaved in your browser.

No install, no server, no build step — just open `paper-graph.html` in a browser.

## Features

### Canvas
- **Infinite pan & zoom** — drag the canvas to pan, scroll to zoom (15%–300%)
- **Free-form node placement** or one-click **Tidy Up** auto-grid layout
- **Edges** drawn between nodes; click an edge to select/delete it

### Nodes
Each node has:
- **Label** (title) — editable inline, Enter to commit
- **Path field** — paste a `file://` path, absolute path (`/home/...`, `C:\...`),
  or an `http(s)` URL. The node auto-detects the type and tags itself
  (`file` / `link` / `note`):
  - links become clickable anchors
  - files get an **open button (⇱)** that opens them via `file://`
    (falls back to copying the path if the browser blocks it)
- **Note field** — free-form text notes
- **Read/unread checkmark** ✓ — dims nodes you've already read
- **Color** — sets the node's left border color

### Interaction
- **Connect:** drag from a node's right-side dot onto another node
- **Multi-select:** shift+click nodes, or shift+drag empty canvas for marquee selection
- **Move groups:** drag any selected node to move all of them together
- **Delete:** Delete/Backspace removes selected nodes/edges
- **Select all:** Ctrl/Cmd+A
- **Search box:** highlights matching nodes, dims the rest

### Persistence
- **Autosave** to browser `localStorage` after every change
- **Save JSON / Load JSON** buttons for manual backups and sharing graphs between machines

### Appearance
- **Dark/light mode toggle** (☀️/🌙 button), preference remembered across sessions

## Usage

1. Open `paper-graph.html` in any modern browser.
2. Double-click empty canvas (or press **+ Node**) to create a node.
3. Type a title, paste a path/link into the path field, add notes.
4. Drag from the right dot of a node to another to connect them.
5. Your graph saves automatically.

## Notes & limitations

- `file://` links are blocked by some browsers for security; the open button
  copies the path to your clipboard as a fallback. In Firefox you can relax this
  via `about:config` → `security.fileuri.strict_origin_policy`.
- Autosave is per-browser/per-machine — use Save/Load JSON to move graphs around.
- No undo history yet; deletions are permanent until the next manual JSON export.

## File format

Graphs are saved as JSON (`format: "paper-graph-v2"`) containing the title,
nodes (id, position, label, path, note, color, read state) and edges
(id, from, to, label).
