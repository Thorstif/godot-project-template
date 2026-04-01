# Godot + VS Code Copilot Agent Setup

Everything the Copilot agent needs to write good GDScript:
engine docs as an MCP tool and custom instructions teaching it
Godot conventions.

---

## What's Included

```
your-godot-project/
├── .github/
│   ├── .gdignore                    # Hides this folder from Godot editor
│   └── copilot-instructions.md      # Godot-specific agent rules
├── .godot-docs/
│   ├── .gdignore                    # Hides docs from Godot editor
│   └── classes/                     # ← XML docs go here (generated)
├── .vscode/
│   ├── extensions.json              # Recommends required extensions?
│   └── mcp.json                     # MCP server configuration
```

---

## Setup Steps

### 1. Install VS Code Extensions

Open VS Code in your project. It will prompt you to install recommended
extensions from `.vscode/extensions.json`. Accept all, or install manually:

- **godot-tools** (`geequlim.godot-tools`) — GDScript LSP, debugging, scene preview
- **GitHub Copilot Chat** — The agent itself

### 2. Export Godot Docs for Your Version

Generate the XML class reference from your exact Godot installation.
This ensures the agent has docs matching your engine version.

**Option A — If `godot` is on your PATH:**
```bash
mkdir -p .godot-docs
godot --doctool .godot-docs --headless
```

**Option B — Point to your Godot binary explicitly:**
```bash
mkdir -p .godot-docs
# macOS example:
/Applications/Godot.app/Contents/MacOS/Godot --doctool .godot-docs --headless
# Windows example:
"C:\Godot\Godot_v4.6-stable_win64.exe" --doctool .godot-docs --headless
# Linux example:
~/Godot/Godot_v4.4-stable_linux.x86_64 --doctool .godot-docs --headless
```

This creates `.godot-docs/doc/classes/` with one XML file per engine class.
Re-run after upgrading Godot.

### 3. Install the Godot Doc MCP Server

Clone and build the MCP server once, somewhere on your machine:

```bash
# Pick a permanent location
cd ~/.godot-mcp
git clone https://github.com/tkmct/godot-doc-mcp.git
cd godot-doc-mcp
pnpm install    # or: npm install
pnpm build      # or: npm run build
```

The `.vscode/mcp.json` already points to this location (`${userHome}/.godot-mcp/godot-doc-mcp/...`).
If you cloned it elsewhere, update the path in `mcp.json`.

Ensure "fast-xml-parser": "5.2.5"

> **Note:** The MCP server uses `tsx` to run TypeScript directly. If you
> prefer a compiled build, run `pnpm build` and point the args to the
> compiled JS output instead.

### 4. Configure the Godot Editor

Make sure the Godot editor's LSP server is enabled (it is by default):

1. Open your project in the Godot editor
2. Go to **Editor → Editor Settings → Network → Language Server**
3. Verify the port is **6005** (default for Godot 4.x)
4. In **Editor → Editor Settings → Text Editor → Behavior → Files**,
   enable **Auto Reload Scripts on External Change**

**Keep the Godot editor open while working in VS Code.** The godot-tools
extension requires the running editor for LSP features (autocomplete,
error reporting, hover docs). The agent sees these diagnostics
automatically through the Problems panel.

### 5. Verify Everything Works

Open VS Code in your project and check:

- [ ] Bottom status bar shows "GDScript" language mode for `.gd` files
- [ ] Hovering over a class name shows type info (godot-tools LSP connected)
- [ ] Open Copilot Chat → click the tools icon (sliders) → you should see
      the `godot_docs` tools from the MCP server
- [ ] Ask Copilot: "Use godot_search to find how CharacterBody3D handles
      movement" — it should call the tool and return real docs

---

## Usage Tips

### Teach the Agent to Check Docs
In your prompts, reinforce the instruction to verify before coding:

> "Implement a dash mechanic for CharacterBody3D. Check godot_get_class
> for CharacterBody3D first to confirm the right properties to use."

### Adding Project-Specific Instructions
For rules specific to YOUR project (your autoloads, your state machine
pattern, your naming for specific systems), create additional instruction
files rather than editing the main one:

```
.github/instructions/
├── combat.instructions.md       # Scoped to res://systems/combat/**
├── ui.instructions.md           # Scoped to res://ui/**
└── networking.instructions.md   # Scoped to res://networking/**
```

Use YAML frontmatter to scope them:
```yaml
---
applyTo: "**/systems/combat/**/*.gd"
---
# Combat System Conventions
...
```

---

## Gitignore Additions

Add these to your `.gitignore`:

```gitignore
# Godot docs cache (generated per-machine from your Godot version)
.godot-docs/classes/

# MCP index cache
.cache/
```

The `.godot-docs/.gdignore` and `.github/.gdignore` files should be committed
so the Godot editor ignores these folders for everyone on the team.

---

## Updating

- **After upgrading Godot:** Re-run `godot --doctool .godot-docs --headless`
- **After updating godot-doc-mcp:** `cd ~/.godot-mcp/godot-doc-mcp && git pull && pnpm install`
- **After changing copilot-instructions.md:** Changes take effect on the next Copilot Chat message

---

## Troubleshooting

**MCP tools don't appear in Copilot's tool list:**
- Check `.vscode/mcp.json` path is correct
- Make sure Node.js 20+ is installed
- Look at the MCP server output in VS Code's Output panel (select the MCP server from dropdown)

**godot-tools LSP not connecting:**
- Is the Godot editor open with this project loaded?
- Check that godot-tools shows as connected in VS Code's status bar
- Try: Ctrl+Shift+P → "GDScript: Connect to Language Server"
- The agent sees LSP diagnostics (errors/warnings) automatically — this
  is the main benefit of keeping the editor running

**Agent still hallucinates methods:**
- Reinforce in your prompt: "Check godot_get_symbol before using any method you're not sure about"
- The copilot-instructions.md already instructs this, but per-message reinforcement helps
