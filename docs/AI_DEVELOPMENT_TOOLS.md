# AI development tools for GOLD SHOP

The live storefront is served from `public/index.html` and uses plain HTML/CSS/JavaScript with a Node.js/Express backend. It is not a React application. Do not migrate frameworks just to add decorative effects. Preserve the existing storefront, Telegram Mini App, API, Supabase schema, order flow, responsive layout, and brand direction.

## Coding-agent skills

These are tools for Claude Code or Codex, not dependencies loaded by customers' browsers. Install them in the local coding-agent environment from the GOLD SHOP repository root.

### Recommended first

- **Impeccable** — design critique, refinement, accessibility, responsive behavior, and performance checks. Particularly suitable for an existing HTML interface. Source: https://github.com/pbakaus/impeccable
- **Matt Pocock's skills** — engineering workflows for clarifying requirements, debugging, and testing. Use only workflows relevant to this JavaScript project; do not introduce TypeScript just to use the skills. Source: https://github.com/mattpocock/skills
- **Cloudflare Security Audit** — defensive source-code security review. Source: https://github.com/cloudflare/security-audit-skill. Follow the skill's isolation requirements; a full audit may take significant time and model usage.

### Optional / explicit use only

- **Hallmark** — design skill for new pages and explicitly requested redesigns/audits. It is not a general-purpose automatic style layer; invoke it by name when intended. Source: https://github.com/Nutlope/hallmark
- **Ponytail** — coding-agent skill/plugin with optional hooks. Review the hook behavior before enabling. Source: https://github.com/DietrichGebert/ponytail
- **Anatomy** — specialized generator for detailed interactive isometric technical illustrations, not a general storefront-design skill. Use only if an explanatory illustration is needed. Source: https://github.com/wheresryan22/anatomy
- **Everything Claude Code** — broad agent configuration bundle. Do not install wholesale until its hooks, commands, MCP integrations, and settings have been reviewed.

## Installation commands

Run these locally from the GOLD SHOP repository root. These commands install tools into the coding agent; they do not change the public website.

### Impeccable (Claude Code or Codex)

```bash
npx impeccable install
```

Reload the coding agent, then initialize the project context once:
- Claude Code: `/impeccable init`
- Codex: `$impeccable init`

### Hallmark (optional)

```bash
npx skills add nutlope/hallmark --agent claude-code
```

For Codex, use `--agent codex` instead. Do not run a Hallmark redesign unless explicitly requested.

### Matt Pocock's skills

For Claude Code:

```bash
claude plugin install mattpocock-skills@claude-plugins-official
```

For Codex:

```bash
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock
```

Choose the plugin route for the selected agent; do not install duplicate copies through both a plugin and skills CLI.

### Cloudflare Security Audit

Follow the current official installation instructions at https://github.com/cloudflare/security-audit-skill#install. The skill is copied from the repository's `skills/security-audit` directory into the selected agent's skills directory. Before a full audit, review the skill's sandbox rules and estimated model/time cost. Do not probe production endpoints or run target-controlled code against live services.

## Frontend library compatibility

- **React Three Fiber** is not a drop-in script. It requires React and `three`; this storefront is plain HTML/CSS/JS. Do not migrate the storefront to React just for a decorative 3D effect.
- **ShaderGradient** and other React-first shader packages should be considered only if a real use case justifies their framework requirements and runtime cost.
- **Liquid-glass effects** should first be prototyped with lightweight CSS `backdrop-filter` on one non-critical element, with a solid-background fallback.
- Prefer native CSS transitions and small vanilla-JS effects. Avoid large animation bundles, autoplay-heavy 3D, and effects that reduce text contrast or mobile performance.

## Safety and change rules

1. Do not add agent skills as production dependencies in `package.json`.
2. Do not alter live API routes, Supabase tables/RLS, bot behavior, order handling, or production secrets as part of skill setup.
3. Before visual changes, inspect the current design and test desktop/mobile, tabs, dialogs, forms, and text contrast.
4. Keep each integration isolated and reversible; validate it before merging.
