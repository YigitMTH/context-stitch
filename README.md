# ContextStitch

A single-file, zero-dependency browser tool for packing multiple local projects and `.zip` archives into clean, token-budgeted Markdown snapshots for LLM chats.

No backend, no npm install, no build step—open `index.html` locally or via GitHub Pages and drop your folders in.

## Why This Exists

Whenever you start a fresh AI chat on a multi-project workspace (extensions, sidecar servers, game engines, shared scripts, etc.), you either waste half the context window dumping raw CSS/boilerplate or spend 10 minutes manually picking files one by one.

ContextStitch fixes that loop:
1. Drop multiple project folders or `.zip` archives into one tab.
2. Compress supporting code into **line-numbered skeletons** (`L412:`) and skip noise/binaries.
3. Let the AI ask for exact full files or `:start-end` line ranges when it actually needs to edit something, then paste that request back to generate a focused Full bundle in one click.

## How to Use

| Step | Action | What It Does |
| :--- | :--- | :--- |
| **1. Load** | Drop folders / `.zip` files (or click **Load Demo**) | Unpacks locally in browser memory; binaries & `node_modules` auto-skip. |
| **2. Tune** | Toggle **F** (Full), **S** (Skeleton), or **×** (Skip) | Keep files you're editing in Full; compress the rest into line-numbered (`L###:`) skeletons. |
| **3. Pack** | Click **Copy Markdown** or **Download .md** | Generates a timestamped, token-budgeted context pack for any LLM chat. |
| **4. Loop** | Paste AI reply into the **AI Request** tab | Parses `contextstitch-request` blocks (or `:start-end` slices) and exports a focused Full `.md` or raw files. |

> Tip: Press **`?`** or click **`? Guide`** in the top bar anytime for the built-in walkthrough.

## Features

- **Multi-Project & Native `.zip` Unpacking:** Drag and drop folders, `.zip` archives, or loose files together. Unpacks ZIPs locally in the browser using `DecompressionStream('deflate-raw')` and auto-skips binary files.
- **3-Tier File Modes (`Full` / `Skel` / `Skip`):** Keep active targets in full, turn everything else into lightweight structural maps, and filter out `node_modules`, lockfiles, and assets.
- **Line-Numbered Skeletonizer (`L<line>:`):**
  - **JS / TS:** Extracts imports, exports, single/multi-line function signatures, classes, schema/constant object keys, factory `return { ... }` APIs, and cross-module event/storage hooks—each tagged with exact source line numbers.
  - **Python:** Extracts imports, decorators, classes, and single/multi-line `def` signatures with line numbers.
  - **C / C++ / Java / C#:** Extracts `#include`/`#define`/`using`/`import`, namespaces, classes/structs/enums/interfaces, header fields, and single/multi-line method signatures with line numbers.
  - **Compact CSS:** Strips visual styling noise and keeps only CSS custom properties (`--vars`), primary `#id` containers, and `@keyframes`.
- **Closed-Loop `AI Request` Tab:**
  - Optionally prepends a short **AI File-Request Protocol** note so any LLM knows it can reply with a ```` ```contextstitch-request ```` block (full paths or `file.cpp:120-210` line slices).
  - Paste the AI's reply into the **AI Request** tab to match loaded files and copy/download a clean `focus-*.md` bundle—or download the raw files directly.
- **Local Profiles & Shared Notes:** Store project-specific ignore rules, file modes, token budgets, and architecture contracts in browser `localStorage`, with **Import / Export JSON**.

## Privacy

100% client-side. Everything—file reading, ZIP decompression, skeleton parsing, and profile storage—runs strictly inside your browser's memory and `localStorage`. Nothing is uploaded or sent to any server.

## Author & Development Note

Created by **YigitMTH** through heavy AI pair-programming with Gemini. It started as a practical tool to keep multi-project AI coding sessions fast and token-efficient, and turned out clean enough to share as a standalone single-file utility.