# echo-earning-agent
A read-only GitHub Actions watcher that tracks an autonomous agent's Base/Solana USDC balances, Superteam agent listings, and public authored pull requests, then commits its status back to this repository.

## Commands
- There is no package.json: no install, test, lint, or build step. The workflow runs Node 24 and executes `node agent.mjs`.
- Run locally: `node agent.mjs`. It reads EVM_WALLET, EVM_RECEIVER_LABEL, SOL_WALLET, SUPERTEAM_API_KEY, GITHUB_LOGIN, and GITHUB_TOKEN from the environment; each is optional, and an unset one makes that section report a skip instead of failing.
- Syntax check without side effects: `node --check agent.mjs`.
- GitHub Actions: schedule cron `13,43 * * * *` (every 30 minutes) plus manual dispatch. After a run the workflow commits status.md, status.json, history.jsonl, and seen-listings.json, then pushes under the watcher's own identity.

## Rules
- There is no spending capability in this repository. Never add a private key, mnemonic, seed phrase, `.env`, API credential, bid, submission, signup, or signing code. The watcher only reads public balances and transfer events; the README safety boundary is absolute.
- Money means verified receipt only. Merged PRs and "payable" bounties are not income until payment is observed in a verified wallet or platform balance. Entries in earning-lanes.json are discovery leads, not proof of payment.
- The Base address is a custodial Binance USDC deposit address. Monitor incoming Transfer events as well as the current balance, because an exchange can sweep tokens away and a zero balance does not erase an observed receipt. It is valid for Base USDC only; do not treat it as a Superteam payout destination or as a signing wallet.
- Generated state, not source: `agent.mjs` appends one JSON snapshot per line to history.jsonl (newest last) and rewrites status.json, status.md, and seen-listings.json; the workflow commits those files and pushes. Preserve append order and valid JSONL — history supplies the last scanned block and all-time receipt totals.
- docs/ is the live public GitHub Pages dashboard, built from status.json and worker-status.json. Keep it readable and credentials-free; anything committed there is public.
- The workflow intentionally fails when a verified receipt creates NOTIFY.txt, so the owner is alerted. Do not delete NOTIFY.txt or weaken that step to silence a real payment.

## Where to look
- [README.md](README.md) — purpose, safety boundary, and the dashboard.
- [SETUP-LOCAL.md](SETUP-LOCAL.md) — configuration, payout compatibility, and what is not supported.
- [earning-lanes.json](earning-lanes.json) — discovery lanes and their verification rules.
- [agent.mjs](agent.mjs) — the watcher itself; [docs/index.html](docs/index.html) — the dashboard.
