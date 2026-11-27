# Design Spec: Selector Dev Constant Injection, Live Visual Tweaker & Workspace Queue Bridge

## 1. Goal & Scope
Extend the existing `oil-oil/selector` codebase in `E:\ClaudeCode\PROJECTS\selector` without breaking the original bookmarklet or `window.__SELECTOR_HOST__` contract:

1. **Dev-Only Dormant / Hotkey Injection**: Auto-inject Selector into local `vite dev` and `next dev` apps with zero production bundle impact. Start in a non-intrusive dormant state (corner pill + `Alt+S` hotkey toggle) so normal page clicking/testing works uninterrupted.
2. **Live Visual Tweak Panel + Numeric Style Diff**: Add a compact visual style tweaker inside the element popover (`padding`, `margin`, `gap`, `fontSize`, `fontWeight`, `borderRadius`, `color`, `backgroundColor`, `width`, `height`, `opacity`) that mutates real DOM styles live for WYSIWYG feedback and exports exact `styleDiff` lines alongside `source` / `selector` / `instruction`.
3. **Same-Origin Workspace Queue Bridge (Pull Mode)**: Add a local dev endpoint `/__selector/feedback` that writes structured feedback batches into the active project's `.tmp/selector-queue.md`. The user triggers the desired Agent session manually with a short command (e.g., `改ui`), eliminating clipboard copying and preventing cross-workspace or cross-session mix-ups.

## 2. Architecture & Module Layout

```
E:\ClaudeCode\PROJECTS\selector\
  src/
    core.js          # Add dormant mode state, tweak Map state, Dev-mode hotkey, i18n keys
    selection.js     # Preserve tweaked elements in clearUnannotatedSelections; revert preview styles on remove/clear
    ui.js            # Add unified Note/Tweak tabs in popover, dormant corner pill, and "Send" action button
    prompt.js        # Append `styleDiff:` block per element when tweaks exist
    export.js        # Add `sendToWorkspace()` posting payload to `HOST.devEndpoint`
    tweak.js         # NEW: baseline capture, live inline style preview, reset/revert, diff calculation
  assets/
    editor.css       # Styles for Note/Tweak tabs, tweak controls, dormant pill, Send button
  scripts/
    build.js         # Include `tweak.js` in `editorParts`; copy adapter assets if needed
  adapters/
    shared.js        # NEW: zero-dep Node handler for `/__selector/*` routes & `.tmp/selector-queue.md`
    vite.js          # NEW: `selectorDevPlugin()` using `apply: 'serve'`, `configureServer`, `transformIndexHtml`
    next.js          # NEW: `createNextAppHandler()`, `createNextPagesHandler()`, `getDevBootstrapScript()`
  docs/
    designs/dev-tweak-bridge.md
    usage-dev-bridge.md
```

## 3. Detailed Behavior & Edge Cases

### 3.1 Dormant / Hotkey Activation (`window.__SELECTOR_DEV__`)
- When `window.__SELECTOR_DEV__` is present (injected by Vite/Next adapter):
  - `dormant` starts `true` (configurable via `HOST.startDormant !== false`).
  - While `dormant === true`:
    - Document click/mousedown/mousemove/keydown selection interception is bypassed (`handleMouseDown`, `handleClick`, `handleMouseMove`, and selection-specific `handleKeyDown` shortcuts do nothing), EXCEPT the activation hotkey (`Alt+S` by default, configurable via `window.__SELECTOR_DEV__.toggleShortcut`).
    - All `.ai-editor-chat` / overlays are hidden; instead, a small floating pill (`.ai-editor-dev-pill`) sits at bottom-right showing `Selector` + pending count badge (if any annotated/tweaked items exist) + `Alt+S` hint.
  - Pressing `Alt+S` or clicking the pill toggles `dormant = false`, mounts/shows `.ai-editor-chat` and overlays, and enters normal Selecting mode.
  - Pressing `Alt+S` or clicking the panel close/hide button in Dev mode returns to `dormant = true` instead of permanently destroying listeners (preserving pending tweaks/notes until sent or cleared).
  - Note: in `isTypingTarget(e.target)` on host inputs, `Alt+S` still works or should `Alt+S` avoid interfering with typing? Require `!e.isComposing`, and check `shortcutMatches(e, toggleShortcut)` with `Alt+S` (safe on Windows/macOS, does not collide with Ctrl+C/Cmd+C/Ctrl+S).

### 3.2 Live Visual Tweaker (`src/tweak.js`)
- Data model: `tweaks = new Map()` keyed by `aiId` (same key as `annotations`).
- Each entry:
  ```js
  {
    el, // Weak/DOM ref check via byAiId(aiId)
    props: {
      [cssProp]: {
        baselineComputed: "8px",
        origInlineValue: "",
        origInlinePriority: "",
        currentValue: "16px",
        unit: "px" // or "color" | "raw"
      }
    }
  }
  ```
- Supported properties (14 properties grouped cleanly):
  1. **Spacing**: `padding-top`, `padding-right`, `padding-bottom`, `padding-left`, `margin-top`, `margin-right`, `margin-bottom`, `margin-left`, `gap`
  2. **Typography & Box**: `font-size`, `font-weight`, `border-radius`, `opacity`, `width`, `height`
  3. **Colors**: `color`, `background-color`
- Behavior:
  - Opening the Tweak tab reads `getComputedStyle(el)` for initial baseline only if a property is not yet tracked in `tweaks.get(aiId)`.
  - Editing any control immediately applies `el.style.setProperty(cssProp, val, "important")` (using `"important"` so live preview always wins over Tailwind/utility/scoped CSS during tweaking), and calls `positionAllOverlays()` via `requestAnimationFrame` so selection box corners resize dynamically.
  - Clicking "Reset" on a property or "Reset All" restores `origInlineValue` / `origInlinePriority` via `el.style.setProperty(...)` or `el.style.removeProperty(cssProp)`, and deletes clean entries from `tweaks`.
  - Color parsing: normalize `rgb(...)` / `rgba(...)` computed values to `#rrggbb` for `<input type="color">` (and skip/disable color picker gracefully if `transparent` / `rgba(..., 0)` while allowing hex/text input).
  - `clearUnannotatedSelections()` in `selection.js` checks `hasElementFeedback(aiId)` (`annotations.has(aiId) || hasTweaks(aiId)`), so clicking another element does NOT discard un-sent tweaks.
  - `removeSelection(el)` and `clearSelection()` revert inline preview styles for cleared elements so no stale inline styles linger on the page.
  - Undo (`pushHistory` / `undo`): snapshot `tweaks` alongside `annotations`, or keep `undo` restoring selection + annotations without corrupting DOM styles; reverting inline styles cleanly on undo if an element is deselected.

### 3.3 Prompt Output (`src/prompt.js`)
- Inside `buildPromptText()`, for each selected element:
  - Existing fields (`selector`, `locator`, `source`, `react`, `vue`, etc.) remain unchanged.
  - If `hasTweaks(aiId)`, emit:
    ```
       styleDiff: padding-top: 8px -> 16px; font-size: 14px -> 12px; color: #64748b -> #0f172a
    ```
  - Only properties where `currentValue !== baselineComputed` are emitted.
  - `updateTags()` shows a visual indicator when an element has either an annotation OR a style tweak (so `Copy` and `Send` buttons enable as expected).

### 3.4 Same-Origin Workspace Bridge (`adapters/shared.js`, `vite.js`, `next.js`)
- Endpoints served under `/__selector/`:
  - `GET /__selector/assets/editor.css` -> serves `dist/assets/editor.css`
  - `GET /__selector/assets/editor.js` -> serves `dist/assets/editor.js`
  - `GET /__selector/assets/bootstrap.js` -> sets `window.__SELECTOR_DEV__ = { endpoint: "/__selector/feedback", queueEndpoint: "/__selector/queue", toggleShortcut: "Alt+S" }` and injects CSS + JS once.
  - `POST /__selector/feedback` -> parses JSON `{ prompt, url, itemCount, timestamp }`:
    - Validates `prompt` is non-empty string and payload <= 1 MB.
    - Creates `<root>/.tmp/` if missing.
    - Appends a timestamped batch section to `<root>/.tmp/selector-queue.md`:
      ```markdown
      <!-- selector-batch: <ISO_TIMESTAMP> -->
      ## UI Feedback Batch (<HH:MM:SS>)
      - Page: <url>
      - Items: <itemCount>

      ```text
      <prompt>
      ```
      ```
    - Returns `200 OK` `{ ok: true, queuePath: ".tmp/selector-queue.md", pendingBatches }`.
  - `GET /__selector/queue` -> returns `{ ok: true, pendingBatches }` (counts `<!-- selector-batch:` markers).
  - `DELETE /__selector/queue` -> clears `.tmp/selector-queue.md` (optional utility).
- **Important HMR Safety on Send**:
  - When `sendToWorkspace()` succeeds (`200 OK`):
    - Show success state on the Send button (`Sent`).
    - Clear selection overlays AND **revert temporary inline preview styles** on the DOM elements so that when the Agent subsequently modifies source files and HMR triggers, leftover inline `style` attributes do not mask the real CSS changes.
    - Optionally return to dormant mode? Keep panel open (or stay in active/paused state) so user sees the confirmation toast, and let user press `Alt+S` or select next element.

### 3.5 Security & Safety Boundaries
- Dev adapters MUST only activate in development (`vite` `apply: "serve"`, `next` `NODE_ENV === "development"` check).
- Endpoint only writes to the fixed relative path `<projectRoot>/.tmp/selector-queue.md` (no user-supplied file paths, no path traversal).
- No eval, no external network calls.
