# GOLD SHOP — pre-redesign rollback snapshot

A point-in-time copy of the live storefront source was saved before the December 10, 2026 redesign.

- Repository: `8v6zngyfgh-wq/gold-shop`
- Original branch: `main`
- Original commit: `4efeff29b86d42ef8e282acec9b255c1902ceb33`
- Backup branch: `backup/pre-redesign-2026-12-10`
- Redesign branch: `redesign/premium-editorial-2026-12-10`

The backup branch was created directly from the original `main` commit and verified to contain the exact same `public/index.html` content.

## Rollback

To restore the pre-redesign version after the redesign is merged, create a new revert/restore pull request from the backup branch (or restore the original `public/index.html` from commit `4efeff29b86d42ef8e282acec9b255c1902ceb33`). Do not force-push or rewrite `main`.

This snapshot is a source-control backup. It does not itself trigger or change a Render deployment.
