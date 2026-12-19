# ContextStitch

A single-file, zero-dependency browser tool for packing multiple local projects, templates, reference datasets, and `.zip` archives into clean, token-budgeted Markdown snapshots for LLM chats—and syncing AI patches, refactors, version bumps, and direct folder saves or `.zip` exports right back.

No backend, no npm install, no build step—open `index.html` locally or via GitHub Pages and drop your folders in.

## Why This Exists

Whenever you start a fresh AI chat on a multi-project workspace (extensions, sidecar servers, game engines, design specs, or structured JSON/JSONL datasets), you either waste half the context window dumping raw boilerplate or spend 10 minutes manually picking files one by one.

ContextStitch fixes the whole loop:

1. Drop multiple project folders or `.zip` archives into one tab—with automatic `.gitignore` filtering, heavy-dir pruning (`.venv`, `.idea`, `node_modules`), persistent live folder handles (`IndexedDB` + 1-click **`↻ Reopen`**), incremental **`Auto ↻`** on tab focus, and smart version-aware ZIP replacement.
2. Tag each folder by role (**`CODE`**, **`TMPL`**, **`DATA`**), compress supporting files into **line-numbered skeletons** (`L412:`) inside a collapsible, resizable folder tree with **`Hide ×`**, and lock your setup with **Preset Lock (`🔒`)** so accidental clicks never break your configuration.
3. Choose an output **Mission Lens** (`Dev / Patch`, `Architect / Co-Pilot`, or `Custom Mission`) and use the two-way **AI Sync** tab so the AI can request exact files/line slices, send copy-button-proof `SEARCH / REPLACE` patches, update your **Architecture Notes**, bump only modified packages (`+0.0.1` / `+0.1`), or refactor files—then inspect colorized Diffs, click **Apply** (with 1-click **Undo**), and either **Save to Folder** directly (parallel writes) or **Download Updated .zip**.

## How to Use

| Step | Action | What It Does |
| :--- | :--- | :--- |
| **1. Load** | Drop folders / `.zip` files (or click **↻ Reopen** / **Load Demo**) | Unpacks locally in browser memory; prunes `.venv`/`.idea`/`node_modules` on scan, applies `.gitignore`, remembers live folders per profile, and gives live folders incremental **`↻`** refresh & parallel **`Save`** buttons. |
| **2. Tune** | Toggle **F** (Full), **S** (Skeleton), **×** (Skip), role pills (**CODE / TMPL / DATA**), & drag splitters | Navigate the collapsible folder tree, resize panes on the fly (double-click any divider to reset), hide skipped files with **`Hide ×`**, separate templates/data from source code, and lock your setup with **`🔒`**. |
| **3. Pack** | Pick a **Mission Lens** and click **Copy Markdown** or **Download .md** | Generates a timestamped, token-budgeted context pack with structured sections (`Active Templates`, `Reference Data`, `Project: ...`) and the optional **AI Sync Protocol** hint. |
| **4. Sync & Save** | Paste AI reply or single copied code block into **AI Sync** | Builds Focused Full packs, previews colorized Diffs with lazy-truncation guard, applies patches/refactors/notes with **↩ Undo**, bumps only modified sub-packages (**`+v Mod`**), and writes to disk or exports per-package/full `.zip`. |

> Tip: Press **`?`** or click **`? Guide`** in the top bar anytime for the built-in walkthrough.

## Features

* **Multi-Project, Incremental Live Folders & Parallel Disk Saves:** Drag and drop folders, `.zip` archives, or loose files together. Uses the File System Access API (`↻ Refresh`, **`Auto ↻`** on tab focus, and parallel **`Save to Folder`**) with `IndexedDB` handle persistence (auto-restore or 1-click **`↻ Reopen`**). Incremental `lastModified + size` checks skip unchanged files and keep binary assets out of RAM until export.
* **Independent Sub-Project Versioning & Per-Package `.zip` Export:** Monorepo / multi-package folders automatically detect each sub-project's `manifest.json`, `package.json`, or `pyproject.toml`, giving every sub-folder its own **`vX.Y.Z`** pill and **`ZIP`** export button. Use **`+v Mod`** (or click the parent `N pkgs • M mod` badge) to bump **only modified packages** by `+0.0.1` (patch) or `+0.1` (minor) while leaving untouched packages unchanged.
* **Dynamic Resizable Splitters:** Drag the clamped vertical/horizontal dividers between the sidebar & code pane, File Inspector columns, and AI Sync paste/diff panes to fit your workflow—double-click any divider to snap back to default. Layout resets cleanly to classic defaults when reopening the tab.
* **Workspace Roles (`CODE` / `TMPL` / `DATA`) & Output Mission Lenses:** Click any project's role pill to separate source code (`## Project: ...`), blueprints/specs (`## Active Templates`), and datasets (`## Reference Data`) in the generated Markdown. Switch the top-bar **Lens** between **Dev / Patch**, **Architect / Co-Pilot**, or a profile-saved **Custom Mission** prompt.
* **Smart Directory Pruning & `.gitignore` Support:** Automatically skips heavy directories (`.venv`, `venv`, `node_modules`, `.git`, `__pycache__`, `.idea`, `.pytest_cache`, `.next`, `*.egg-info`) during folder scans, and parses per-project `.gitignore` rules with a quick toggle.
* **Collapsible Folder Tree, `Hide ×` & Preset Lock (`🔒`):** Browse projects in an expandable folder tree with per-folder `F / S / ×` bulk actions, hide skipped files from the sidebar while keeping them searchable, and lock file modes (`🔒` — enabled automatically on profile JSON import) to prevent accidental changes.
* **Line-Numbered Skeletonizer (`L<line>:`):**
  * **JS / TS:** Extracts imports, exports, single/multi-line function signatures, classes, schema/constant object keys, factory `return { ... }` APIs, and cross-module event/storage hooks—each tagged with exact source line numbers.
  * **Python:** Extracts imports, decorators, classes, typed dataclass/Pydantic/Enum fields, module-level constants, and single/multi-line `def` signatures with line numbers, plus `pyproject.toml` version detection.
  * **C / C++ / Java / C#:** Extracts `#include`/`#define`/`using`/`import`, namespaces, classes/structs/enums/interfaces, header fields, and single/multi-line method signatures with line numbers.
  * **Structured Data & Docs (JSON / JSONL / Markdown / Compact CSS):** Summarizes large JSON record collections by key/title/preview, shows `L1` header + recent tail records for `.jsonl`/`.ndjson` logs, preserves `# Heading` and `[Bracketed]` sections in Markdown, and strips CSS noise down to `--vars`, primary `#ids`, and `@keyframes`.
* **Two-Way `AI Sync` Tab (Copy-Button-Proof):**
  * **`contextstitch-request`:** Matches exact files or `:start-end` line slices and exports a clean `focus-*.md` bundle or raw files.
  * **`contextstitch-patch` & `contextstitch-file`:** Supports `FILE: project/path` inside the block (survives chat apps' Copy Code button), auto-matches bare `SEARCH / REPLACE` blocks, tolerates GitHub branch-suffixed roots (e.g. `repo-main/src/app.py` → `repo/src/app.py`), and surfaces clear `MISMATCH` diagnostics if a target cannot be resolved.
  * **Diff Preview + Lazy-AI Guard + `↩ Undo`:** Colorized unified diff preview for every patch, file, or notes update, automatic warning (unchecked by default) if a full-file replacement drops 40%+ lines or contains `// ... rest of code` stubs, and 1-click multi-step Undo.
  * **`contextstitch-notes` & `contextstitch-update`:** Copy-button-proof Architecture Notes updates (`NOTES: replace` / `NOTES: append`, plus a manual **`→ As Notes`** fallback saved directly to browser `localStorage`) and `bump:` (supports sub-projects and `+0.0.1`/`+0.1`), `rename:`, `delete:`, and `ignore:` refactor directives.
* **Local Profiles & Multi-Tab Sync:** Create, switch, **delete**, lock, import, and export workspace profiles (`localStorage` + JSON) with custom ignore rules, file modes, project roles, mission prompts, token budgets, and architecture notes—synced live across open tabs.

## Privacy

100% client-side. Everything—file reading/writing, ZIP decompression/repacking, diffing, skeleton parsing, and profile/handle storage—runs strictly inside your browser. Nothing is uploaded or sent to any server.

## Author & Development Note

Created by **YigitMTH** through heavy AI pair-programming with Gemini. It started as a practical tool to keep multi-project AI coding sessions fast and token-efficient, and turned out clean enough to share as a standalone single-file utility.