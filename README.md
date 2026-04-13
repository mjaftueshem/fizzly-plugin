# Fizzly — Interface Design Review Plugin

A two-agent Claude Code plugin that analyzes webpages or interface screenshots for UI/UX and copy issues, then generates corrected artifacts.

## Install

```bash
claude plugin install github:mjaftueshem/fizzly-plugin
```

## Usage

```
/fizzly https://example.com
/fizzly /path/to/screenshot.png
```

## What It Does

1. **Design analysis** — scores UI/UX issues 1-10 across information architecture, interaction design, and visual UI
2. **Copy analysis** — scores copy issues 1-10 with before/after examples for every suggestion
3. **Artifact generation** — generates redesigned interface and/or rewritten copy as artifacts

## Agents

- `fizzly-designer` — Senior UI/UX designer, covers structure, interaction, and visual hierarchy
- `fizzly-copywriter` — Senior UX copywriter, covers headlines, CTAs, microcopy, and body copy

## Requirements

- Claude Code with WebFetch tool access
- Internet connection for URL analysis (or local file for screenshot analysis)
