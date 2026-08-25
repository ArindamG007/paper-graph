# Paper Graph

> **An infinite canvas for mapping research papers, files, and ideas.**
> Single file · No install · Autosaves in your browser

**Paper Graph** is a single-file, dependency-free research paper organizer.
It gives you an infinite canvas where you create nodes for papers, files, and
ideas; connect them with labeled edges; and keep everything autosaved in your
browser.

No install, no server, no build step — just open `paper-graph.html` in a browser.

## Features

### Canvas
- **Infinite pan & zoom** — drag the canvas to pan, scroll to zoom (15%–300%)
- **Tidy Up** — force-directed auto-layout that clusters connected papers and
  resolves card overlaps, animated smoothly (seeded from current positions, so
  it refines your layout rather than scrambling it)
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
- **Undo / Redo:** Ctrl/Cmd+Z · Ctrl/Cmd+Shift+Z (or Ctrl/Cmd+Y) — up to 60 steps
- **Fit view:** press `F` or click ⤢ Fit to smoothly zoom so the whole graph is visible
- **Search box:** highlights matching nodes, dims the rest
- **Help:** press `?` for the keyboard-shortcuts dialog

### Persistence
- **Autosave** to browser `localStorage` after every change
- **Save JSON / Load JSON** buttons for manual backups and sharing graphs between machines

### Appearance
- **Dark/light mode toggle** (☀️/🌙 button), preference remembered across sessions
- Polished visuals: edge hover highlighting, halo'd edge labels, smooth theme transitions, custom favicon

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
- Deletions can be undone (Ctrl+Z), but closing the tab without a JSON export
  loses history beyond what autosave captured.

## File format

Every Paper Graph export is a JSON file identified by its `format` field:

```json
{ "format": "paper-graph-v2", "title": "...", "nodes": [...], "edges": [...] }
```

It contains the title, nodes (id, position, label, path, note, color, read
state) and edges (id, from, to, label).

The **Load JSON** dialog uses this field to verify a file was produced by Paper
Graph: exports load normally, files without the identifier but with a valid
`nodes` array trigger a confirmation prompt, and anything else is rejected.
