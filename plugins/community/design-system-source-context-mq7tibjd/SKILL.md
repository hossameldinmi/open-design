# Design System Source Context

This file is generated during setup and should be treated as source evidence for the design-system project. Use it before writing or revising DESIGN.md, previews, tokens, UI kit examples, or assets.

## Company / Product

Canonical design-system title: lets create a design Design System

lets create a design system for Balsm healthcare ecosystem

## GitHub Repositories

- https://github.com/balsm-health/balsm-core

Connector status: GitHub connector is not configured; repository intake will use local git credentials or authenticated GitHub CLI when possible.

### GitHub Connector Intake Runbook

GitHub repository intake is required before drafting the design system:
1. For each linked repository, run the bounded intake command before writing design-system files. The command tries this-device access first (`git clone`, then authenticated GitHub CLI via `gh auth login --web`) and uses the Composio GitHub connector only as a connector-platform fallback.
   - `"$OD_NODE_BIN" "$OD_BIN" tools connectors github-design-context --repo 'https://github.com/balsm-health/balsm-core' --output context/github/balsm-health-balsm-core.md`
2. Do not call GitHub connector tree/content/raw tools directly from the agent. Large repositories can trigger `CONNECTOR_OUTPUT_TOO_LARGE`; the bounded intake command is the only allowed GitHub repository intake path for this workflow.
3. The intake command selects design-system-relevant source files plus available logos/icons/fonts and writes a reviewable evidence note plus file snapshots under `context/github/`; keep those files as the source evidence for this design-system project.
4. If you already hit `CONNECTOR_OUTPUT_TOO_LARGE` or `CONNECTOR_RATE_LIMITED` from a direct connector call, do not stop and do not retry the same direct tool. Run the bounded intake command above, then inspect the written snapshots.
5. Treat `Read method: git-clone` as the preferred this-device path. Treat `Read method: connector` as valid connector-platform fallback evidence when local git/GitHub CLI could not read the repository.
6. The command is strict: if the bounded intake command cannot write snapshot files, stop and explain the permission, GitHub CLI login, connection, rate-limit, or clone problem. Do not use ad-hoc public GitHub browsing, memory, or URL-only inference for design-system files.
7. Inspect the generated evidence note plus snapshots for README, package manifests, Tailwind/theme/token files, global CSS, font declarations, component source for buttons/forms/navigation/cards/tables, layout shells, icons/logos/assets, and representative app entry files.
8. Use that evidence to create or update `DESIGN.md`, `colors_and_type.css`, `README.md`, `SKILL.md`, `preview/`, `ui_kits/app/`, `assets/`, and `fonts/` so the Design System tab can review the output as a reusable package.

## Local Code

Linked folders readable by the local agent:
- /Volumes/Dev/Balsm/Balsm-Core

### Local Folder Intake Runbook

Local folder intake is required before drafting from linked local code folders:
1. For each linked folder, run the bounded local intake command before writing design-system files:
   - `"$OD_NODE_BIN" "$OD_BIN" tools connectors local-design-context --path '/Volumes/Dev/Balsm/Balsm-Core' --output context/local-code/Balsm-Core.md`
2. The command selects design-system-relevant source files plus available logos/icons/fonts, writes a reviewable evidence note, and copies snapshots under `context/local-code/`.
3. Inspect the generated evidence note plus snapshots for README, package manifests, Tailwind/theme/token files, global CSS, font declarations, component source, layout shells, icons/logos/assets, and representative app entry files.
4. If the command cannot read a linked folder or write snapshots, stop and explain the local file access problem instead of inventing tokens from the folder name.

Copied browser-selected code snapshot files under `context/local-code/`: none.

## Design And Brand Resources

Figma files selected: none.

Locally parsed Figma summaries under `context/figma/`: none.
Fonts, logos, and assets selected: none.

Uploaded brand asset files under `assets/`: none.

## Notes

**Intake completed 2026-06-09 via git clone** (not via bounded OD connector tool — OD daemon was unreachable on `http://127.0.0.1:63864`). Cloned to `balsm-core-source/` in project root. All evidence was read directly from the cloned repository.

**Source:** `[balsm-health/balsm-core](https://github.com/balsm-health/balsm-core)` — a mature, open-source healthcare platform for Egypt and the Arabic-speaking world. The canonical design system lives at `agents/skills/balsm-design/` in the source repo.

**What was captured from source evidence:**
- `design.md` (47 KB) — full design contract from source repo
- `designs_and_type.css` (12 KB) — all CSS tokens, type classes, spacing, shadows, motion specs
- `brand/` — logo SVG, PNG (color + reverse), watercolor background pattern
- `agents/skills/balsm-design/SKILL.md` — agent-reusable skill entrypoint
- `agents/skills/balsm-design/README.md` — full design-system manual
- `agents/skills/balsm-design/preview/` — 17 review cards (colors, type, spacing, components, brand)
- `agents/skills/balsm-design/ui_kits/balsm_pharmacy/` — Pharmacy POS/UI kit (JSX components, CSS, working HTML entry)
- `agents/skills/balsm-design/patient_app/` — Patient app prototype (iOS frame, auth flow, self-report, home, data)
- `agents/skills/balsm-design/chats/` — design conversation logs (2 files)
- Architecture docs: C4 model diagrams, subdomain map, routing strategies, 14 persona definitions
- AGENTS.md rules: coding standards, UI design guidelines, AI governance

**Product slices documented:**
1. Pharmacy Standalone — local server, POS, inventory, customer profiles
2. Full Care Loop — patient app, doctor encounter, digital Rx → pharmacy POS
3. Balsm Network — paid cloud tier with cross-entity sharing

**Key design decisions confirmed from evidence:**
- Five-petal color system (aqua, emerald, blue, mint, violet) — no single primary
- Warm olive-gray neutrals (`#6B6B60` wordmark), never cool/blue-gray
- Montserrat display + IBM Plex Sans body + IBM Plex Sans Arabic for RTL
- Five type sizes (12–72px), 4px base spacing
- Radius scale: 6px chips → 28px app icons; default card radius 14px
- Warm soft shadows, no glassmorphism
- Signature ease `cubic-bezier(0.16, 1, 0.3, 1)` — calm, never bouncy
- Dynamic Arabic `بَلسَم` (with diacritics) required

**Mapped to project:**
- `DESIGN.md` — updated with full system from evidence
- `colors_and_type.css` — all CSS tokens copied verbatim from source
- `brand/` — logo SVG, PNGs, background pattern
- `build/` — directory created (no runtime icons found in source)
- `preview/` — 17 review cards from source
- `ui_kits/pharmacy/` — Pharmacy POS JSX components + CSS + HTML entry
- `ui_kits/patient_app/` — Patient app prototype components
- `source_examples/` — 8 original component files
- `chats/` — design conversation logs
- `SKILL.md`, `README.md` — copied from source agent skill

## Review Contract

- `/design-systems/create` only collected setup inputs. All GitHub extraction, local evidence intake, source reading, design-system construction, package audit, and artifact writes should happen inside this project workspace.
- DESIGN.md is the canonical source of truth.
- Use the canonical design-system title above for headings, README/SKILL names, preview labels, and UI-kit copy unless inspected evidence proves a more accurate product name. Never title the system from URL protocol text such as `https`.
- colors_and_type.css should hold concrete reusable tokens when the source evidence supports them; if fonts/ contains preserved font files, colors_and_type.css must bind those files with @font-face, @import, or url(...) references so typography does not fall back to substitute fonts.
- README.md and SKILL.md should make the extracted system reusable as a real Open Design design-system package.
- README.md should include a source-backed Product Overview/Product Context section, source repository or source folder references, package contents, a concrete `## Preview Manifest` listing every generated `preview/*.html` card, and reuse workflow, similar to Claude Design exports.
- SKILL.md should include YAML frontmatter with `name`, `description`, and `user-invocable`, plus Claude-style reusable skill sections: What is inside, Source context, When to use this skill, How to use, and Design system highlights. The usage guidance should point agents at README.md, DESIGN.md, colors_and_type.css, preview/, assets/, build/, fonts/, source_examples/, and ui_kits/app/.
- README.md, SKILL.md, DESIGN.md, and ui_kits/app/README.md must describe the final focused preview cards and `ui_kits/app/` paths, not old scaffold names such as `preview/typography-scale.html` or `ui_kits/generated_interface/`.
- preview/ should contain small reviewable HTML cards for typography, color themes, spacing, radius, shadows, brand assets, and component evidence.
- source_examples/ or equivalent root/nested source files should preserve selected high-signal original components when snapshots include substantial app/component source, similar to Claude Design exports that keep files like SelectModelButton.tsx or ChatNavBar/index.tsx alongside the package. These examples should contain substantive original implementation code, not tiny stubs that only share the component name.
- ui_kits/app/ should contain an applied interface example, plus substantive role-based files under `ui_kits/app/components/` when the source snapshots include representative app shells, navigation, chat/input surfaces, or reusable components. `ui_kits/app/README.md` should explain structure, component files, usage, design notes, and source basis. `ui_kits/app/index.html` must load `../../colors_and_type.css`, must load/import/compose the modular component files, and must mount/render the composed interface instead of staying as a standalone generic static mock or disconnected script list. If the entry directly loads `.jsx`/`.tsx` files, include React, ReactDOM, and Babel standalone scripts and expose each loaded component as `window.ComponentName` / `globalThis.ComponentName`, or write compiled browser-ready JavaScript instead. For chat/workspace evidence, cover app shell, sidebar/navigation, assistant/list rail, chat area, input bar/composer, and message bubble/comment roles; the app shell component must compose those roles into one product-like surface. Placeholder component shells are not sufficient.
Claude-style UI-kit entry contract:
- When `ui_kits/app/components/*.jsx` or `*.tsx` files exist, `ui_kits/app/index.html` must behave like a runnable browser entry, not a static mock.
- Use the same structure as Claude Design exports: load React, ReactDOM, and Babel standalone scripts, load `../../colors_and_type.css`, create a `#root`, load each component script from `components/`, then render the composed `App` component.
- `App.jsx` must assign `window.App = App` (or `globalThis.App = App`), and every directly loaded component file must expose the same browser global for its component name.
- Use this skeleton for direct JSX component kits, replacing the component list only when evidence supports different names:
```html
<script src="https://unpkg.com/react@18.3.1/umd/react.development.js"></script>
<script src="https://unpkg.com/react-dom@18.3.1/umd/react-dom.development.js"></script>
<script src="https://unpkg.com/@babel/standalone@7.29.0/babel.min.js"></script>
<link rel="stylesheet" href="../../colors_and_type.css">
<div id="root"></div>
<script type="text/babel" src="components/Sidebar.jsx"></script>
<script type="text/babel" src="components/AssistantsList.jsx"></script>
<script type="text/babel" src="components/ChatArea.jsx"></script>
<script type="text/babel" src="components/MessageBubble.jsx"></script>
<script type="text/babel" src="components/InputBar.jsx"></script>
<script type="text/babel" src="components/App.jsx"></script>
<script type="text/babel">
const { App } = window;
const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<App />);
</script>
```
- Preview cards and UI-kit visuals should explicitly label or model source-backed modules from the captured evidence instead of generic placeholder modules.
- assets/, build/, fonts/, and context/ should preserve logos, app icons, tray icons, installer/runtime icons, wordmarks, font files, provenance, and source notes for future projects and package consumers.
Claude-style build asset contract:
- When evidence includes `context/.../files/build/...`, create a root `build/` directory and copy representative runtime assets there with their original filenames and path intent, such as `build/icon.png`, `build/logo.png`, `build/tray_icon.png`, and `build/icon.ico`.
- Copy those runtime assets byte-for-byte from the captured `context/.../files/...` snapshots. Do not redraw, re-encode, optimize, or substitute generated placeholders for files that the evidence already captured.
- Do not satisfy build/runtime icon evidence by only renaming those files into `assets/`. `assets/` may include convenience aliases, but root `build/` must preserve the source runtime files for future agents and package consumers.
- `preview/brand-assets.html` should reference at least some real preserved files from `build/` or `assets/` with `<img>`, `<picture>`, `<object>`, or CSS `url(...)`, and README.md / SKILL.md should mention `build/` in the package manifest when it exists.
- preview/brand-assets.html should visibly reference preserved files from assets/ or build/ instead of recreating logos/icons as inline placeholder drawings.
- GitHub evidence must come from the bounded `github-design-context` command, not direct connector tree/content/raw tool calls. The command tries this-device git first, authenticated GitHub CLI second, and connector-platform fallback only when local access cannot read the repository.
- Linked local folder evidence should come from the bounded `local-design-context` command, which writes a local evidence note and snapshots under `context/local-code/` before final design-system rules are drafted.
- Before marking the design system ready, run `"$OD_NODE_BIN" "$OD_BIN" tools connectors design-system-package-audit --path . --fail-on-warnings` and fix every reported error or warning.
- Draft design systems cannot be used by other projects until published.

## Provenance

Formalized by Open Design from candidate a3c7b402-ad1a-464d-834b-d9d07e05bd38.
