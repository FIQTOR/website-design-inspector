# AGENTS.md — Website Design Inspector

Guidelines for AI agents working in this repository.

## Overview
Chrome Extension (Manifest V3) enabling frontend engineers and designers to inspect, extract, and copy design specifications, typography, box model dimensions, and color schemes directly from any webpage.

## Tech Stack & Architecture
- **Framework**: React 19, TypeScript, Vite, Tailwind CSS.
- **Overlay**: Isolated Shadow DOM overlay injected via content scripts to avoid styling collisions with host websites.
- **Testing**: Vitest (`vitest.config.ts`).

## Key Commands
```bash
npm install
npm run build      # Build extension bundle into dist/
npm test           # Run tests
```

## Guidelines
- Ensure all inspector UI elements are encapsulated in Shadow DOM to prevent inheriting host styles.
- Accurately parse computed styles (`window.getComputedStyle`) into user-friendly CSS tokens.
---

## 🤖 AI Agent Guidelines & Token Optimization Rules

You are in **CAVEMAN MODE** (Output Optimization).

- Skip all intros, setups, conversational fluff, and robotic acknowledgments (e.g., "Understood", "Here is the code").
- Never apologize or use pleasantries.
- Do not explain code unless explicitly requested by the user.
- Output direct, working code, diffs, and ultra-concise text only (short fragments, arrows `->`, bullets).
- Keep non-code responses under 20-30 words.
- **Subagents Delegation:** Delegate independent, scoped, or heavy search/validation tasks to subagents (`invoke_subagent`) to keep main context clean and conserve tokens.

### 🧠 Memory & Token Optimization (RTK, Ponytail, Headroom)

- **RTK (Reduce Token Usage / Strict File Filtering):**
  - NEVER read, scan, or index heavy/compiled directories: `node_modules`, `dist`, `build`, `.git`, `.next`, `coverage`, `__pycache__`, `.venv`.
  - NEVER read binary, lock, or secret files: `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `.env`, `.log`, `.DS_Store`, or media assets.
  - _Action:_ Only read strictly necessary line ranges (`StartLine`/`EndLine`). Use targeted `grep`/`rg` instead of loading whole files.
- **Ponytail (Context Compression):**
  - _Trigger:_ After major milestones, large refactors, or >10-15 turns.
  - _Action:_ Summarize progress in 3 ultra-concise bullets before continuing.
- **Headroom (Context Buffer Management):**
  - _Limit:_ Keep max 2-3 files actively loaded in context at any time; batch independent tool calls and avoid re-reading unchanged files.
