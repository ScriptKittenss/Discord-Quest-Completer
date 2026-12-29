# Contributing to Script Kittens Quest Completer

Thanks for helping! This is a small open-source tool (Vue 3 + Tauri v2 + Rust)
that finishes Discord quests without downloading multi-gigabyte games.
First-time contributors are welcome — start with a `good first issue`.

## Quick start (frontend only, ~5 minutes)

You do NOT need Rust to work on the UI.

```bash
git clone https://github.com/ScriptKittenss/Discord-Quest-Completer.git
cd Discord-Quest-Completer
corepack enable
pnpm install
pnpm dev
```

That runs the Vue frontend in your browser. Most UI, docs, and translation
contributions only need this.

## Full desktop app (Tauri)

You need Rust (stable) + the Tauri v2 prerequisites for your OS:
https://v2.tauri.app/start/prerequisites/

```bash
pnpm install
pnpm tauri:dev
```

## Before you open a PR

1. Comment on the issue first so two people don't build the same thing.
2. Keep the PR small — one fix or feature per PR.
3. Run `pnpm build` (type-check + Vite build) and make sure it passes.
4. Describe what changed and how you tested it, in your own words.
   Screenshots for UI changes help a lot.
5. If you used AI tools, say so in the PR — that's fine here,
   just make sure you understand and tested the change yourself.

## Good first contributions

- Add a missing game to `src/utils/game-overrides.ts`
- Translate the README into your language (`README.<lang>.md`)
- UI polish, accessibility labels, keyboard shortcuts
- Docs: troubleshooting, FAQ, setup guides for your OS
- Tests for the helpers in `src/utils/`

## Reporting bugs

Use the bug report template. Include your OS, app version, the game/quest
name, and what Discord showed. Screenshots beat paragraphs.

## Questions

Open a Discussion or ask in our Discord: https://discord.gg/2v9F7bp94F

By contributing you agree your work is licensed under the MIT License.
