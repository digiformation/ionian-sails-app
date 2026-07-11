# M0 — Assembly Line Consolidation (Handoff Brief)

*Cowork handoff, 10-07-2026. Slice M0 of the SaaS roadmap (`10-07-2026-saas-target-architecture.md`). Written for execution by **Claude Sonnet 5 in Claude Code** — this brief contains all decisions; do not redesign. If the same failure occurs twice, STOP and report back instead of trying a third approach.*

*Copy this file into the `docs/` folder of each repo before its session: `ionian-boatworks-app`, `ionian-marine-tech`, `ionian-sails-app`, `digiform`. Each Claude Code session executes ONLY the section for the repo it is opened in.*

## Goal

One assembly line across all four repos: **pnpm everywhere, GitHub Actions everywhere, database migrations applied by CI to staging**. No feature work, no dependency upgrades beyond what the lockfile switch requires, no refactoring.

## Ground rules (all repos)

- Feature branch → PR. **Never push to main.** One PR per repo.
- **Never build or deploy locally on Windows.** Verify by pushing the branch and watching the PR checks / Actions run.
- Do not touch application code except where this brief says so.
- Workflow style: mirror the existing `digiform` / `ionian-boatworks-app` `deploy.yml` exactly (pinned action SHAs, pnpm setup, node 22, `pnpm install --frozen-lockfile`, `pnpm run deploy` with `CLOUDFLARE_API_TOKEN` + `CLOUDFLARE_ACCOUNT_ID` secrets).

## Manual prerequisites (Nemo, before the sessions — Claude Code must verify, not create)

1. **Staging Supabase project.** Free-tier constraint: 2 active projects per organization, and both slots are taken (boatworks prod + marine-tech). Resolution decided: create a **second Supabase organization** (e.g. `digiform-staging`) and one free project `platform-staging` in it. (After M4 frees the marine-tech slot, staging can move back into the main org if desired.)
2. In the `ionian-boatworks-app` GitHub repo, add secrets: `STAGING_DB_URL` (the staging project's Postgres connection string, from Supabase dashboard → Connect → direct connection) and `PRODUCTION_DB_URL` (same for the production project). *(GitHub Free + private repos: protected environments are unavailable, so the production gate is a manually triggered workflow instead — see Repo A.)*
3. For `ionian-marine-tech`: add `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` secrets to the GitHub repo (same values as the other repos), and **disconnect the Cloudflare Git integration** (Workers Builds) for the `ionian-marine-tech` worker in the Cloudflare dashboard — otherwise deploys double-fire once Actions is live. Do the disconnect only after the PR merges and the first Actions deploy succeeds.
4. For `ionian-sails-app`: add the same two Cloudflare secrets.

## Repo A — `ionian-boatworks-app`

Already pnpm + GitHub Actions; this repo only gains the migration pipeline.

1. Add `.github/workflows/migrations.yml`:
   - **On pull_request** touching `supabase/migrations/**`: job `staging-migrate` — checkout, install [Supabase CLI setup action](https://github.com/supabase/setup-cli), run `supabase db push --db-url "$STAGING_DB_URL" --include-all` (env from secret). This makes every schema PR prove itself against staging before review.
   - **Production: `workflow_dispatch` only** (GitHub Free + private repo — no protected environments). Job `production-migrate` triggers exclusively via manual "Run workflow" from the Actions tab, with a required input `confirm` that must equal `apply` (job step fails otherwise). Same command against `PRODUCTION_DB_URL`. Nothing applies to production automatically on merge; the human gate is the dispatch click itself.
   - Concurrency group per ref; `permissions: contents: read`.
2. Add a line to `README.md` under a new "Migrations" heading: migrations are applied by CI (staging on PR, production on approved merge); never applied by hand.

**Done when:** a test PR that adds a no-op migration (e.g. `0004_m0_pipeline_test.sql` containing `select 1;` as a comment-only migration — use `-- m0 pipeline test`) shows the staging job green; after merge, a manual workflow dispatch with `confirm: apply` runs the production job green. Then delete that test migration in the same PR series if it bothers you — or keep it, it's harmless.

## Repo B — `ionian-marine-tech`

1. **Lockfile hygiene:** repo currently has `package-lock.json` *and* `pnpm-workspace.yaml`. Standardize on pnpm: delete `package-lock.json`, run `pnpm install` to generate `pnpm-lock.yaml`, commit it. Delete `pnpm-workspace.yaml` if it lists no packages beyond the root (verify first — if it exists only as scaffolding noise, remove it).
2. Add `.github/workflows/deploy.yml` mirroring boatworks' workflow (Cloudflare secrets only — this app reads `SUPABASE_URL`/`ADMIN_EMAIL` from `wrangler.jsonc` vars and the service key from a Cloudflare Secret, so the workflow needs no Supabase env).
3. Confirm `.env` is gitignored (it exists in the working tree).

**Done when:** PR checks pass, merge to main triggers an Actions deploy that succeeds, and the live site still serves (spot-check `/` and `/admin/login`). Nemo then disconnects the Cloudflare Git integration (prerequisite 3).

## Repo C — `ionian-sails-app`

1. npm → pnpm: delete `package-lock.json`, generate and commit `pnpm-lock.yaml`.
2. Add `.github/workflows/deploy.yml`, same template (Cloudflare secrets only — static app, no backend).

**Done when:** merge to main produces a green Actions deploy and the live demo still renders.

## Repo D — `digiform`

Verification only, expected no-op: confirm workflow matches the shared template and pnpm version pinning is consistent with the other repos (`pnpm/action-setup` with `version: 10`). If drift is found, fix in a small PR; otherwise close with "no changes needed."

## Out of scope for M0 (do not do)

Dependency upgrades, Next.js config changes, schema changes (beyond the no-op test migration), any M1 work (feature merge), renaming repos or workers, touching the `template` repo.

## Report format (end of each session)

Per repo: branch name, PR link, checks status, anything that deviated from this brief and why. Deviations that change behavior require Nemo's sign-off before merge.
