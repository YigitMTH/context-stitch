# ContextStitch

A single-file, zero-dependency browser tool for packing multiple local projects and `.zip` archives into clean, token-budgeted Markdown snapshots for LLM chats—and syncing AI patches, refactors, version bumps, and direct folder saves or `.zip` exports right back.

No backend, no npm install, no build step—open `index.html` locally or via GitHub Pages and drop your folders in.

## Why This Exists

Whenever you start a fresh AI chat on a multi-project workspace (extensions, sidecar servers, game engines, shared scripts, etc.), you either waste half the context window dumping raw CSS/boilerplate or spend 10 minutes manually picking files one by one.

ContextStitch fixes the whole loop:

1. Drop multiple project folders or `.zip` archives into one tab (with automatic `.gitignore` filtering, heavy-dir pruning for `.venv`/`.idea`/`node_modules`, live **`↻ Refresh`** from disk, and smart version-aware ZIP replacement).

2. Compress supporting code into **line-numbered skeletons** (`L412:`) using a collapsible folder tree with **`Hide ×`** and a **Preset Lock (`🔒`)** so accidental clicks never break your setup.

3. Use the two-way **AI Sync** tab so the AI can request exact files/line slices, send copy-button-proof `SEARCH / REPLACE` patches, update your **Architecture Notes**, bump versions, or refactor files—then inspect colorized Diffs, click **Apply** (with 1-click **Undo**), and either **Save to Folder** directly or **Download Updated .zip**.

## How to Use

| Step | Action | What It Does |
| :--- | :--- | :--- |
| **1. Load** | Drop folders / `.zip` files (or click **Load Demo**) | Unpacks locally in browser memory; prunes `.venv`/`.idea`/`node_modules` on scan, applies `.gitignore`, and gives live folders **`↻`** refresh & **`Save`** buttons. |
| **2. Tune** | Toggle **F** (Full), **S** (Skeleton), or **×** (Skip) | Navigate the collapsible folder tree, hide skipped files with **`Hide ×`**, and lock your setup with **`🔒`** once tuned. |
| **3. Pack** | Click **Copy Markdown** or **Download .md** | Generates a timestamped, token-budgeted context pack with the optional **AI Sync Protocol** hint. |
| **4. Sync & Save** | Paste AI reply or single copied code block into **AI Sync** | Builds Focused Full packs, previews colorized Diffs with lazy-truncation guard, applies patches/refactors/notes with **↩ Undo**, and writes to disk or exports `.zip`. |

> Tip: Press **`?`** or click **`? Guide`** in the top bar anytime for the built-in walkthrough.

## Features

- **Multi-Project, Live Folder Read/Write & Native `.zip` Export:** Drag and drop folders, `.zip` archives, or loose files together. Uses the File System Access API (`↻ Refresh` & `Save to Folder`) to read and write edited folders straight on disk, replaces older versioned ZIPs in-place, and builds fresh `.zip` archives locally with binary assets preserved.
- **Smart Directory Pruning & `.gitignore` Support:** Automatically skips heavy directories (`.venv`, `venv`, `node_modules`, `.git`, `__pycache__`, `.idea`, `.pytest_cache`, `.next`, `*.egg-info`) during folder scans, and parses per-project `.gitignore` rules with a quick toggle.
- **Collapsible Folder Tree, `Hide ×` & Preset Lock (`🔒`):** Browse projects in an expandable folder tree with per-folder `F / S / ×` bulk actions, hide skipped files from the sidebar while keeping them searchable, and lock file modes (`🔒` — enabled automatically on profile JSON import) to prevent accidental changes.
- **Line-Numbered Skeletonizer (`L<line>:`):**
  - **JS / TS:** Extracts imports, exports, single/multi-line function signatures, classes, schema/constant object keys, factory `return { ... }` APIs, and cross-module event/storage hooks—each tagged with exact source line numbers.
  - **Python:** Extracts imports, decorators, classes, typed dataclass/Pydantic/Enum fields, module-level constants, and single/multi-line `def` signatures with line numbers, plus `pyproject.toml` version detection.
  - **C / C++ / Java / C#:** Extracts `#include`/`#define`/`using`/`import`, namespaces, classes/structs/enums/interfaces, header fields, and single/multi-line method signatures with line numbers.
  - **Compact CSS:** Strips visual styling noise and keeps only CSS custom properties (`--vars`), primary `#id` containers, and `@keyframes`.
- **Two-Way `AI Sync` Tab (Copy-Button-Proof):**
  - **`contextstitch-request`:** Matches exact files or `:start-end` line slices and exports a clean `focus-*.md` bundle or raw files.
  - **`contextstitch-patch` & `contextstitch-file`:** Supports `FILE: project/path` inside the block (survives chat apps' Copy Code button), auto-matches bare `SEARCH / REPLACE` blocks, tolerates GitHub branch-suffixed roots (e.g. `repo-main/src/app.py` → `repo/src/app.py`), and surfaces clear `MISMATCH` diagnostics if a target cannot be resolved.
  - **Diff Preview + Lazy-AI Guard + `↩ Undo`:** Colorized unified diff preview for every patch, file, or notes update, automatic warning (unchecked by default) if a full-file replacement drops 40%+ lines or contains `// ... rest of code` stubs, and 1-click multi-step Undo.
  - **`contextstitch-notes` & `contextstitch-update`:** Copy-button-proof Architecture Notes updates (`NOTES: replace` / `NOTES: append`, plus a manual **`→ As Notes`** fallback saved directly to browser `localStorage`) and `bump:`, `rename:`, `delete:`, and `ignore:` refactor directives.
- **Local Profiles & Shared Notes:** Create, switch, **delete**, lock, import, and export workspace profiles (`localStorage` + JSON) with custom ignore rules, file modes, token budgets, and architecture notes.

## Privacy

100% client-side. Everything—file reading/writing, ZIP decompression/repacking, diffing, skeleton parsing, and profile storage—runs strictly inside your browser. Nothing is uploaded or sent to any server.

## Author & Development Note

Created by **YigitMTH** through heavy AI pair-programming with Gemini. It started as a practical tool to keep multi-project AI coding sessions fast and token-efficient, and turned out clean enough to share as a standalone single-file utility.