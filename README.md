<div align="center">

<img src="assets/banner.svg" alt="novel-atlas · interactive novel atlas" width="100%">

<h1>novel-atlas · Interactive Novel Atlas</h1>

<p><b>Turn a novel into a world you can walk into.</b></p>

<p>Reader · world map · character network · growth curve · romance lines · item atlas — all in one offline HTML file.</p>

[![validate](https://github.com/lilinshuei/novel-atlas/actions/workflows/validate.yml/badge.svg)](https://github.com/lilinshuei/novel-atlas/actions/workflows/validate.yml)
[![License](https://img.shields.io/badge/license-MIT-2ea44f?style=flat-square)](LICENSE)
[![npm](https://img.shields.io/npm/v/novel-atlas?style=flat-square)](https://www.npmjs.com/package/novel-atlas)
[![dsh-plugin](https://img.shields.io/badge/topic-dsh--plugin-1f6feb?style=flat-square)](https://github.com/topics/dsh-plugin)
[![Runtime deps](https://img.shields.io/badge/runtime%20deps-0-lightgrey?style=flat-square)](#requirements)

[English](README.md) · [简体中文](README.zh-CN.md)

</div>

---

## The problem

An ordinary reader gives you one linear stream of text. But the hard part of a long, world-building-heavy novel is remembering the people, factions, places, realms — and how they relate.

novel-atlas splits the same book into six cross-linked views: where you are, who is present, which map you are on, how relationships change, when someone breaks through, and which items belong to whom. The output is a single HTML file: double-click to open, send it to anyone.

## What you get

- **Six views, not six documents** — read, plot, relationship graph, world map, growth curve, romance lines and item atlas share one dataset; click a character to jump to their chapters.
- **One command to build** — extract → build → verify, zero model calls by default, no `npm install` needed.
- **Single-file offline delivery** — CSS, JS, data and maps all inline; no server, no broken links.
- **Drafts you can correct** — character grouping, region assignment and romance targets are marked as drafts; edit `data/*.json` and rebuild without touching generated HTML.
- **Incremental enhancement for huge HTML** — for 10 MB+ generated novel pages, the legacy route can add a single map without rewriting the original file.

## Install

### One-line npm install (recommended)

```powershell
dsh plugin --profile web add novel-atlas
```

In the DSH desktop "Add plugin" dialog, enter only the package name `novel-atlas` — do not paste the whole command.

The package is published to the npm registry: shortest command, no GitHub access required. Use `--profile desktop` for the desktop app; restart DSH after installing.

### Install from GitHub

```powershell
dsh plugin --profile web add github:lilinshuei/novel-atlas
```

Use this to track the latest commit, or when npm is slow.

### Manual install

```bash
git clone https://github.com/lilinshuei/novel-atlas.git
mkdir -p ~/.dsh/skills
cp -r novel-atlas ~/.dsh/skills/
```

The final path is `~/.dsh/skills/novel-atlas/SKILL.md`. The repo root is the skill itself.

## Quick start

### 1. Extract the source text

```bash
node scripts/extract.cjs "your-book.epub" --out data
```

Supports .txt / .epub / .pdf; PDF requires local Python with pymupdf.

### 2. Build the atlas

```bash
node scripts/build.cjs --data data --out out/book.html
```

To keep only some views, add `--only read,map,rel`.

### 3. Verify with real rendering

```bash
node scripts/verify.cjs out/book.html --sizes 1440x900,390x844 --shots shots
```

Only exit code 0 counts as a pass; failures are listed in the `fails` array.

## Limits

- Extraction is a statistical draft; not every character or item assignment is guaranteed correct — review the key fields.
- Map quality depends on how much place and direction detail the text provides; it does not invent geography.
- DRM-protected books are not supported; only use text you have the right to process.

## Requirements

| Item | Requirement |
|---|---|
| Runtime | Node.js ≥ 18 |
| Third-party packages | Zero npm dependencies |
| PDF input | Local Python + pymupdf (not needed for TXT / EPUB) |
| Output size | Grows with the book; usually a few MB to tens of MB |

## What's in the repo

```
novel-atlas/
├── scripts/
├── views/
├── templates/
├── lib/
├── references/
├── legacy/
├── lib/index.js          # DSH plugin adapter (zero dependencies)
├── cordis.patch.yml      # DSH mount declaration
├── tools/                # repo self-checks + adapter smoke test
└── README.md
```

- scripts/ — four deterministic scripts: extract / build / verify / add-view
- views/ — read, plot, rel, map, curve, items, love, overview
- templates/ — single-file shell, themes and runtime
- lib/ — bundled CDP, EPUB, text and map primitives, zero npm dependencies
- references/ — data contracts, injection flow, map rules, pitfalls
- legacy/ — older assets for incrementally enhancing existing huge HTML

## Security & privacy

- **Zero telemetry** — no usage reporting, no analytics, no external calls.
- **Local execution** — everything runs on your machine; network access only happens inside commands you run yourself.
- **No file deletion** — scripts follow a "add only, never delete" rule; cleanup is explained first and leaves a rollback path.
- **No credentials** — the repo contains no accounts, tokens, cookies or absolute local paths. Report issues privately via [SECURITY.md](SECURITY.md).

## More skills in this series

| Skill | One line |
|---|---|
| **[pc-privacy-shield](https://github.com/lilinshuei/pc-privacy-shield)** | You can see your screen. Their screenshots can't. |
| **[blank-workbench](https://github.com/lilinshuei/blank-workbench)** | One sentence, one workbench you can actually use. |
| **[task-complete-chime](https://github.com/lilinshuei/task-complete-chime)** | Task finished? Stop staring at the screen. |
| **[phone-media-transfer-android-app](https://github.com/lilinshuei/phone-media-transfer-android-app)** | App can't find its folder? Push the files in from your PC. |
| **[source-to-app](https://github.com/lilinshuei/source-to-app)** | From source code to double-click ready — one command away. |

## License

MIT © 2026 lilinshuei. Original design; third-party dependencies and assets are attributed in their own directories.

---

If this saved you time, drop a **Star** so more people can find it.
