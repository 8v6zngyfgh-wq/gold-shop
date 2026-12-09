# Using the supplied tools in GOLD SHOP through ChatGPT

This document records what can actually be used in the current workflow. It does not claim that third-party coding-agent plugins have been installed inside ChatGPT.

## What is and is not connected

ChatGPT can inspect public GitHub source, read GOLD SHOP files through the connected GitHub integration, reason with the documented methods, and make reviewed repository changes through GitHub. It cannot run another vendor's installer inside the ChatGPT runtime or register Claude Code/Codex plugins as native ChatGPT skills.

Therefore:
- Impeccable: use its design vocabulary and audit/critique checklist as a review method; do not claim the Impeccable plugin or its automatic hook is installed in ChatGPT.
- Everything Claude Code (ECC): selectively apply research-first work, explicit verification, small reversible changes, and security awareness. Do not copy its full harness, hooks, MCP configuration, or settings bundle into this project.
- Matt Pocock skills: apply relevant engineering workflows (diagnosis, TDD where practical, architecture review, and code review). The repository's native plugin installation commands target other coding agents, not ChatGPT.
- Cloudflare Security Audit: use its defensive review structure for source inspection. Its full multi-agent workflow expects a supported local coding-agent harness, subagents, Node.js, git, and sandboxed execution; a GitHub-only read cannot honestly be called a completed full audit.
- Liquid Glass JS: do not install by default. It uses WebGL 2 and html2canvas page sampling; test only in an isolated branch/prototype, with a non-WebGL fallback and mobile performance checks.
- ShaderGradient and React Three Fiber: do not add to the existing storefront. They are React/Three.js tools, while the current storefront is vanilla HTML/CSS/JS. Reconsider only if the product architecture is intentionally changed for a concrete feature.

## Required workflow for ChatGPT-assisted changes

1. Read the current source and the relevant project instructions before editing.
2. State the intended scope and protected systems.
3. Work on a separate Git branch and keep changes narrow.
4. For design work, inspect mobile and desktop behavior, contrast, keyboard focus, touch targets, and all affected states.
5. For security work, collect code evidence and distinguish confirmed vulnerabilities from hypotheses; do not probe production.
6. Review the diff and run available static checks. If no browser/Telegram runtime is available, disclose that limitation.
7. Open a pull request for review. Do not merge or deploy unless the owner explicitly approves.

## GOLD SHOP-specific constraints

- Preserve the existing dark/luxury storefront direction and clear text contrast.
- Preserve the current plain HTML/CSS/JS architecture unless a separate migration is approved.
- Do not change order flow, manager-confirmed pricing/delivery, Telegram bot, API contracts, Supabase schema/RLS, or production configuration during tooling adoption.
- Do not add any of these repositories as customer-facing production dependencies just because they are useful to coding agents.
