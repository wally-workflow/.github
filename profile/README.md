# wally-workflow (staging)

**Start here: [`admin-platform`](https://github.com/wally-workflow/admin-platform).**

This organization is the staging tier of the Wally product fleet. It contains
the Admin control plane; Tax, Wealth, Workforce, and Ledger platforms; the Tax
Content Factory; Competitive Intelligence; and the shared Fleet Architecture.

To materialize the complete local source layout, clone Admin and run its
idempotent onboarding command:

```bash
git clone https://github.com/wally-workflow/admin-platform.git
cd admin-platform
./onboard.sh          # or ./onboard.sh --json for agents
```

That command checks prerequisites, clones every declared operational repository
into the correct layout, creates declared local env files from committed
examples, reports custody-data status honestly, and emits machine-readable
`nextActions` for credentials, custody hydration, and verification. A complete
clone is not a production-readiness claim; each platform must pass its declared
verification tier.

Full contract: [`admin-platform/ONBOARDING.md`](https://github.com/wally-workflow/admin-platform/blob/main/ONBOARDING.md).

## Fleet repositories

| Capability | Repository |
|---|---|
| Control plane and onboarding | [`admin-platform`](https://github.com/wally-workflow/admin-platform) |
| Shared architecture and contracts | [`fleet-architecture`](https://github.com/wally-workflow/fleet-architecture) |
| Tax platform | [`tax-platform`](https://github.com/wally-workflow/tax-platform) |
| Tax source-pack production | [`tax-content-factory`](https://github.com/wally-workflow/tax-content-factory) |
| Wealth platform | [`wealth-platform`](https://github.com/wally-workflow/wealth-platform) |
| Workforce platform | [`workforce-platform`](https://github.com/wally-workflow/workforce-platform) |
| Ledger core | [`ledger-platform-core`](https://github.com/wally-workflow/ledger-platform-core) |
| Ledger intelligence | [`ledger-platform-intelligence`](https://github.com/wally-workflow/ledger-platform-intelligence) |
| Ledger agent fleet | [`ledger-platform-agent-fleet`](https://github.com/wally-workflow/ledger-platform-agent-fleet) |
| Competitive intelligence | [`competitive-intelligence-platform`](https://github.com/wally-workflow/competitive-intelligence-platform) |

## Rules of the road

- Do not clone operational repositories by hand; let `admin-platform` place
  them according to `fleet.manifest.json`.
- Secrets never go in Git. Placeholders live in `.env.example` files; real
  values come from the team vault into ignored local files.
- Sandbox (`wally-workflow-sandbox`), staging (here), and production
  (`SimpleJacksTax`) have separate credentials. Promotion is a deliberate,
  gated step — never part of onboarding.
- Follow a repository's `AGENTS.md` when present and its README/runbooks for
  repository-specific operating rules. Missing agent protocols are governance
  backlog, not permission to infer unsafe behavior.
