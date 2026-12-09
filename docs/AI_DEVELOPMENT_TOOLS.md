# AI development tools for GOLD SHOP

This project is a production storefront served from `public/index.html` with a Node.js/Express backend. It is not a React application. Keep the storefront, Telegram Mini App, API, Supabase schema, order flow, and existing visual system working; do not migrate frameworks just to add an effect library.

## Recommended agent skills

These are coding-agent tools, not runtime dependencies of the storefront. Install them in the local coding-agent environment from the project root; do not add them to `package.json`.

### Recommended

- **Impeccable** — frontend design critique and refinement. Use for focused UI work while preserving GOLD SHOP's existing light luxury direction, responsive behavior, accessibility, and contrast. Source: https://github.com/pbakaus/impeccable
- **Matt Pocock's skills** — engineering workflows such as test-driven changes and bug diagnosis. Use the JavaScript/testing workflows; do not introduce TypeScript solely to use the skill. Source: https://github.com/mattpocock/skills
- **Cloudflare Security Audit** — defensive source-code security review. Source: https://github.com/cloudflare/security-audit-skill. Follow its isolation requirements: do not run target-controlled builds, tests, or probes against production or shared services unless the required sandbox is available.
- **Hallmark** — optional design skill for a new page or an explicitly requested redesign/audit. It says not to apply itself to an existing design unless the user names Hallmark. Source: https://github.com/Nutlope/hallmark

### Optional / not enabled by default

- **Ponytail** — coding-agent workflow/plugin with hooks. Review the hook behavior and permissions before enabling it. Source: https://github.com/DietrichGebert/ponytail
- **Everything Claude Code** — broad agent configuration bundle. Do not install wholesale without reviewing hooks, commands, MCP integrations, and settings first.
- **Anatomy** — specialized tool for detailed interactive isometric technical illustrations, not a general storefront-design skill. Use only if the site needs an explanatory technical illustration. Source: https://github.com/wheresryan22/anatomy

## Install the recommended skills locally

Use one agent target at a time and run these commands from the GOLD SHOP repository root.

### Claude Code

```bash
npx skills add pbakaus/impeccable -a claude-code
npx skills add mattpocock/skills -a claude-code
npx skills add Nutlope/hallmark -a claude-code
```

Cloudflare's repository contains the skill under `skills/security-audit`; follow its current README for the exact copy/install procedure and review its sandbox requirements before running a full audit.

### Codex

```bash
npx skills add pbakaus/impeccable -a codex
npx skills add mattpocock/skills -a codex
npx skills add Nutlope/hallmark -a codex
```

After installation, restart/reload the coding agent if it does not discover the new skills. Skills are loaded by the coding agent; they do not execute in the public website for visitors.

## Frontend libraries: compatibility decision

- **React Three Fiber** is not a drop-in script for this project. It requires React and `three` (the current project storefront is plain HTML/CSS/JS). Do not migrate the storefront to React for a decorative 3D effect.
- **ShaderGradient** and other React-first shader packages should be considered only if a real use case justifies their runtime cost and framework requirements.
- **Liquid-glass effects** should first be prototyped with lightweight CSS/backdrop-filter on a single non-critical UI element, with a solid-background fallback for browsers that do not support it.
- Prefer native CSS transitions and small vanilla-JS effects for the current storefront. Avoid large animation bundles, autoplay-heavy 3D, and effects that reduce text contrast or mobile performance.

## Safety / change rules

1. Do not add any of these tools as production dependencies unless the storefront actually imports them.
2. Do not alter live API routes, Supabase tables/RLS, bot behavior, order handling, or production secrets as part of skill setup.
3. Before any visual change, inspect the current page and test desktop/mobile, all tabs, dialogs, forms, and text contrast.
4. Keep each integration isolated and reversible; validate the build and behavior before merging.
