# AI development tools for GOLD SHOP

The live storefront is `public/index.html` and uses plain HTML/CSS/JavaScript. The backend is Node.js/Express in `server.js`. This is not a React application.

## Important distinction

The supplied repositories contain a mix of coding-agent skills and browser-side UI libraries. They are not all installable into ChatGPT. ChatGPT can use their documented methods during work and can make reviewed changes through the connected GitHub integration, but it cannot run third-party installers inside its own runtime or register Claude Code/Codex plugins as native ChatGPT skills.

The project-specific rules for ChatGPT-assisted work are in [CHATGPT_WORKFLOW.md](./CHATGPT_WORKFLOW.md), and repository-wide engineering constraints are in [../AGENTS.md](../AGENTS.md).

## Reviewed tools

| Repository | Type | GOLD SHOP decision |
|---|---|---|
| [Impeccable](https://github.com/pbakaus/impeccable) | Coding-agent design skill | Apply its design critique, polish, accessibility, responsive, and performance review methods. Its CLI/plugin and automatic design hook are not installed in ChatGPT. |
| [Everything Claude Code (ECC)](https://github.com/affaan-m/ECC) | Broad agent harness/configuration bundle | Adopt selected research-first, verification, security, and workflow practices only. Do not copy the full hooks, MCP configuration, commands, or settings bundle into this repository. |
| [Matt Pocock Skills](https://github.com/mattpocock/skills) | Engineering skills for coding agents | Apply relevant bug-diagnosis, TDD, architecture, and code-review workflows. Its plugin installation targets supported coding agents, not ChatGPT. Do not introduce TypeScript just to use a skill. |
| [Cloudflare Security Audit](https://github.com/cloudflare/security-audit-skill) | Multi-stage source-code security audit skill | Adapt its evidence-based, defensive review method. A full audit requires a supported local harness, subagents, Node.js/git, and sandboxed execution; GitHub source inspection alone is not a full audit. |
| [Liquid Glass JS](https://github.com/dashersw/liquid-glass-js) | Browser UI library | Do not install by default. It uses WebGL 2 and html2canvas page sampling. Consider only an isolated prototype with a fallback and mobile performance measurements. |
| [ShaderGradient](https://github.com/ruucm/shadergradient) | React shader-gradient renderer | Not a drop-in for the current vanilla storefront; requires React and React Three Fiber dependencies. |
| [React Three Fiber](https://github.com/pmndrs/react-three-fiber) | React renderer for Three.js | Not a drop-in for the current storefront. Do not migrate the shop to React for decorative effects alone. |

## If a separate coding-agent environment is used later

These commands are informational and must be run in the relevant local coding-agent environment, not in ChatGPT:

### Impeccable

```bash
npx impeccable install
```

Then reload the supported coding agent and run `/impeccable init` (Claude Code) or `$impeccable init` (Codex). See the [official README](https://github.com/pbakaus/impeccable).

### Matt Pocock Skills

Claude Code:

```bash
claude plugin install mattpocock-skills@claude-plugins-official
```

Codex:

```bash
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock
```

Choose one supported installation route; do not install duplicate copies. See the [official README](https://github.com/mattpocock/skills).

### Cloudflare Security Audit

Follow the current [official installation instructions](https://github.com/cloudflare/security-audit-skill#install). The skill must be copied into a supported agent's skills directory with links resolved. Review sandbox requirements and estimated cost before running a full audit. Do not probe production endpoints or execute untrusted target code against live services.

### ECC

Use the [official repository and Russian guide](https://github.com/affaan-m/ECC). Do not use a one-command wholesale install for this project: review individual components, hooks, plugins, permissions, and scripts first.

## Frontend integration policy

- Prefer native CSS transitions and small vanilla-JS effects.
- Do not add coding-agent skills as production dependencies in `package.json`.
- Do not add WebGL, page-capture, React, Three.js, or shader packages without a concrete feature requirement, isolated prototype, license/source review, fallback, and measured mobile performance.
- Preserve readability, contrast, responsive behavior, storefront flows, Telegram Mini App behavior, API contracts, Supabase schema/RLS, and production configuration.
