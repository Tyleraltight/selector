# Selector (Local Enhanced Fork)

Fork of `oil-oil/selector` located at `E:\ClaudeCode\PROJECTS\selector`.

## Commands
- `npm run build` — compiles `src/*.js` into `dist/assets/editor.js`, `dist/assets/editor.css`, and `dist/assets/payload-*.css`.
- `npm test` — runs `tests/dev-bridge.test.mjs` (unit + Vite/Next adapters + real Chrome CDP E2E).
- `npm run check` — runs `npm run build && npm test`.

## Architecture Notes
- `src/core.js`..`src/context.js` are concatenated into a single IIFE by `scripts/build.js` (keep `src/*.js` free of ESM `import`/`export` and outer IIFEs).
- `DEV` (`window.__SELECTOR_DEV__`) is strictly separated from `HOST` (`window.__SELECTOR_HOST__`) so bookmarklet and extension seams remain unaffected.
- `adapters/` (`shared.js`, `vite.js`/`.mjs`, `next.js`/`.mjs`) are zero-dependency Node modules providing dev-only injection and `.tmp/selector-queue.md` workspace queuing.
