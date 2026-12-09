# GOLD SHOP — repository instructions

## Project facts
- The customer storefront is `public/index.html`: plain HTML, CSS, and vanilla JavaScript.
- The backend is Node.js/Express in `server.js`; Supabase and the Telegram bot are production-critical.
- The site and Telegram Mini App must remain visually consistent while the Mini App still feels like an app.
- Do not introduce React, TypeScript, a build system, or a large UI framework without a separately approved technical case.

## Non-negotiable safety boundaries
- Never expose, print, commit, or rotate secrets. Do not edit real environment values.
- Do not change production API routes, order processing, Telegram bot behavior, Supabase schema/RLS, storage policies, or deployment settings as part of a visual task.
- Do not run destructive tests, fuzz production endpoints, submit fake orders, or probe live customer data.
- Treat external skills, scripts, copied snippets, and package install hooks as untrusted until reviewed.
- Make changes on a dedicated branch. Keep each change small and reversible. Do not merge or deploy without explicit approval.

## Design review (adapted from Impeccable)
Before editing an existing interface:
1. Inspect the existing page and identify its current design language; preserve it rather than applying a generic redesign.
2. Check hierarchy, spacing, typography, contrast, focus states, touch targets, responsive behavior, and loading/performance.
3. Review the entire flow, not only the first screen: navigation, catalog, product details, favorites, cart, checkout, tracking, forms, dialogs, and error/empty states where present.
4. Keep text readable on every background. Avoid low-contrast overlays, decorative arrows, excessive glass, gradients, animation, and nested cards.
5. Prefer targeted improvements to a full redesign. Do not change copy, prices, business rules, or product data unless requested.
6. Verify narrow mobile and desktop layouts. If browser/runtime testing is unavailable, state that clearly and do not claim it passed.

## Engineering workflow (adapted from Matt Pocock's skills and ECC)
- Clarify the observable behavior and acceptance criteria before implementation.
- For bugs: reproduce or isolate the failure, identify the root cause, make the smallest fix, and add a regression check.
- Prefer vanilla JavaScript and existing project conventions. Do not add TypeScript solely to use an external skill.
- Review the full diff for unintended changes, duplicated logic, unsafe DOM insertion, missing error handling, and accessibility regressions.
- Run the checks that are actually available. Report exact commands/results and distinguish static review from browser, Telegram, or production testing.
- Keep documentation aligned with the actual code. Do not claim a dependency, skill, or feature is installed unless it is present and verified.

## Security review (adapted from Cloudflare Security Audit)
- Map trust boundaries: browser input, Telegram WebApp data, API requests, manager/admin operations, Supabase access, and external services.
- Trace authorization and validation at the server boundary; never trust client-side role flags or user-supplied prices/statuses.
- Check secrets handling, authentication, authorization, input validation, output encoding, file/image handling, rate limits, dependency risks, and error leakage.
- Every finding must include file/line evidence, an exploit precondition, impact, and a practical remediation. Label unverified hypotheses as hypotheses.
- Keep reviews read-only unless a fix is explicitly requested. Do not reproduce findings against production or real customer records.

## Frontend effects policy
- Use native CSS and small vanilla-JS effects first.
- Liquid-glass-js is WebGL 2-based and uses html2canvas for page sampling; do not add it globally. Only consider an isolated prototype with a fallback after measuring mobile cost and reviewing its source.
- ShaderGradient and React Three Fiber require a React-based setup and Three.js; they are not drop-in additions to this vanilla storefront.
- Any proposed visual dependency must justify its bundle/runtime cost, mobile GPU use, accessibility, fallback, license, and maintenance status before installation.
