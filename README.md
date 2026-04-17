# PDF Notes Generator

A single-file React web app that turns any PDF lecture into structured AI-powered study notes — no backend, no install, just open in browser.

Built as a personal productivity tool using Vibe Coding with Claude.

---

## What it does

1. Upload any PDF (lecture slides, textbook chapters, papers)
2. Set section priorities (High / Formula-heavy / Moderate / Skip)
3. Claude analyzes the content and generates structured Markdown study notes
4. Download notes or view history across sessions

---

## How to use

1. Download `notes_generator.html`
2. Open in any modern browser (Chrome / Safari / Firefox)
3. Paste your Claude API key in the config panel
4. Upload a PDF and click Generate

No installation, no dependencies, no server required.

---

## Technical details

| Component | Implementation |
|---|---|
| Frontend | React 18 (loaded via CDN, no build step) |
| PDF parsing | pdf.js — client-side text extraction |
| AI backend | Claude API (configurable endpoint) |
| Storage | localStorage for session history |
| Styling | Pure CSS with dark mode support |

**Supported API endpoints:**
- Anthropic official (`api.anthropic.com`)
- OpenRouter
- Custom proxy endpoints

---

## Why this exists

Writing study notes manually from 60-page lecture PDFs takes hours. This tool reduces it to under a minute — and the priority labeling (High / Formula / Moderate / Skip) makes the output immediately actionable for exam prep.

---

## Tech stack

`React` · `pdf.js` · `Claude API` · `Vanilla CSS` · `localStorage`
