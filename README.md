# ContextStitch

A single-file, zero-dependency browser tool for packing multiple local projects and `.zip` archives into clean, token-budgeted Markdown snapshots for LLM chats—and syncing AI patches, refactors, version bumps, and direct folder saves or `.zip` exports right back.

No backend, no npm install, no build step—open `index.html` locally or via GitHub Pages and drop your folders in.

## Why This Exists

Whenever you start a fresh AI chat on a multi-project workspace (extensions, sidecar servers, game engines, shared scripts, etc.), you either waste half the context window dumping raw CSS/boilerplate or spend 10 minutes manually picking files one by one.

ContextStitch fixes the whole loop:
1. Drop multiple project folders or `.zip` archives into one tab (with live **`↻ Refresh`** from disk and smart version-aware ZIP replacement).
2. Compress supporting code into **line-numbered skeletons** (`L412:`) and skip noise/binaries.
3. Use the two-way **AI Sync** tab so the AI can request exact files/line slices, send surgical `SEARCH / REPLACE` patches, update your **Architecture Notes**, bump versions, or refactor files—then inspect colorized Diffs, click **Apply** (with 1-click **Undo**), and either **Save to Folder** directly or **Download Updated .zip**.

## How to Use

| Step | Action | What It Does |
| :--- | :--- | :--- |
| **1. Load** | Drop folders / `.zip` files (or click **Load Demo**) | Unpacks locally in browser memory; live folders get **`↻`** disk-refresh & **`Save`** buttons, and versioned ZIPs replace older copies cleanly. |
| **2. Tune** | Toggle **F** (Full), **S** (Skeleton), or **×** (Skip) | Keep files you're editing in Full; compress the rest into line-numbered (`L###:`) skeletons. |
| **3. Pack** | Click **Copy Markdown** or **Download .md** | Generates a timestamped, token-budgeted context pack with the optional **AI Sync Protocol** hint. |
| **4. Sync & Save** | Paste AI reply into **AI Sync** (or click **`Save`** / **`ZIP`** / **`vX.Y.Z`**) | Builds Focused Full packs, previews colorized Diffs with lazy-truncation guard, applies patches/refactors/notes with **↩ Undo**, and writes to disk or exports `.zip`. |

> Tip: Press **`?`** or click **`? Guide`** in the top bar anytime for the built-in walkthrough.

## Features

- **Multi-Project, Live Folder Read/Write & Native `.zip` Export:** Drag and drop folders, `.zip` archives, or loose files together. Uses the File System Access API (`↻ Refresh` & `Save to Folder`) to read and write edited folders straight on disk, replaces older versioned ZIPs in-place, and builds fresh `.zip` archives locally with binary assets preserved.
- **3-Tier File Modes (`Full` / `Skel` / `Skip`):** Keep active targets in full, turn everything else into lightweight structural maps, and filter out `node_modules`, lockfiles, and assets.
- **Line-Numbered Skeletonizer (`L<line>:`):**
  - **JS / TS:** Extracts imports, exports, single/multi-line function signatures, classes, schema/constant object keys, factory `return { ... }` APIs, and cross-module event/storage hooks—each tagged with exact source line numbers.
  - **Python:** Extracts imports, decorators, classes, and single/multi-line `def` signatures with line numbers.
  - **C / C++ / Java / C#:** Extracts `#include`/`#define`/`using`/`import`, namespaces, classes/structs/enums/interfaces, header fields, and single/multi-line method signatures with line numbers.
  - **Compact CSS:** Strips visual styling noise and keeps only CSS custom properties (`--vars`), primary `#id` containers, and `@keyframes`.
- **Two-Way `AI Sync` Tab:**
  - **`contextstitch-request`:** Matches exact files or `:start-end` line slices and exports a clean `focus-*.md` bundle or raw files.
  - **`contextstitch-patch` (`SEARCH / REPLACE`):** Applies surgical line-level patches to large files with mismatch detection so broken hunks never silently corrupt code.
  - **Diff Preview + Lazy-AI Guard + `↩ Undo`:** Colorized unified diff preview for every patch/file update, automatic warning (unchecked by default) if a full-file replacement drops 40%+ lines or contains `// ... rest of code` stubs, and 1-click multi-step Undo.
  - **`contextstitch-notes` & `contextstitch-update`:** 1-click Architecture Notes updates (replace/append) plus `bump:`, `rename:`, `delete:`, and `ignore:` refactor directives.
- **Local Profiles & Shared Notes:** Create, switch, **delete**, import, and export workspace profiles (`localStorage` + JSON) with custom ignore rules, file modes, token budgets, and architecture notes.

## Privacy

100% client-side. Everything—file reading/writing, ZIP decompression/repacking, diffing, skeleton parsing, and profile storage—runs strictly inside your browser. Nothing is uploaded or sent to any server.

## Author & Development Note

Created by **YigitMTH** through heavy AI pair-programming with Gemini. It started as a practical tool to keep multi-project AI coding sessions fast and token-efficient, and turned out clean enough to share as a standalone single-file utility.
