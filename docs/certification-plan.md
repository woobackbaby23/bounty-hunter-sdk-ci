# Bounty Hunter AI — SDK certification

Public portfolio demonstration of a bounded, read-only integration test for the Make.fun SDK. Production application source and business logic are excluded.

## Acceptance criteria
- Node.js 24 and an independently verified SDK release >= 0.2.0.
- Manual-only workflow on a standard GitHub-hosted Linux runner, five-minute timeout, no token permissions, no secrets, no wallet.
- Exact package version and verified integrity; immutable action revision if an external action is needed.
- GET-only Make.fun discovery, bounded pagination, duplicate detection, detail and requirements retrieval.
- No entry submission, payment, deployment or automatic scheduling.

## Evidence status
Repository access verified. Live SDK execution has not been performed. Dependency integrity and runner cost safeguards must be established before activation. Results will distinguish live observations from synthetic tests.

Official SDK: https://github.com/makedotfun/makefun-sdk
