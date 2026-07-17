# wally-workflow (staging)

**Start here: [`admin-platform`](https://github.com/wally-workflow/admin-platform).**

This organization is the staging tier of the Wally fleet (tax, wealth, ledger
platforms plus the admin control plane). To get a working local setup — human
or agent — you need exactly one command:

```bash
git clone https://github.com/wally-workflow/admin-platform.git
cd admin-platform
./onboard.sh          # or ./onboard.sh --json for agents
```

That command checks prerequisites, clones every fleet repository into the
correct layout, creates local env files from committed examples, reports
custody-data status honestly, and emits machine-readable `nextActions` for the
few steps that require credentials (vault secrets, custody hydration).

Full contract: [`admin-platform/ONBOARDING.md`](https://github.com/wally-workflow/admin-platform/blob/main/ONBOARDING.md).

## Rules of the road

- Do not clone platform repos by hand; let `admin-platform` place them.
- Secrets never go in Git. Placeholders live in `.env.example` files; real
  values come from the team vault into ignored local files.
- Sandbox (`wally-workflow-sandbox`), staging (here), and production
  (`SimpleJacksTax`) have separate credentials. Promotion is a deliberate,
  gated step — never part of onboarding.
- Each repository has an `AGENTS.md` defining the agent operating protocol.
