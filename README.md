# hudcostreets/.make-it-so

Hudson County Complete Streets' [make-it-so] deployment: members ask for changes to [the website][www] in plain language, an agent proposes them as a preview, and admins accept them into the site's repos.

This repo is only HCCS's configuration. It pins make-it-so by commit, as a user rather than a fork ([make-it-so's "Deploying"][deploying]):

```
make-it-so.jsonc     the deployment: admins, the site, which paths the agent may edit, limits
wrangler.jsonc       HCCS's Cloudflare settings only: account, route, mail sender, D1 and R2 names
package.json         make-it-so, pinned by full commit SHA
pnpm-workspace.yaml  make-it-so's dependency versions (`mkit lock`), and which may run install scripts
```

Nothing here is a credential. The Cloudflare API token lives in an uncommitted `.envrc` (mode 600), and the Worker's secrets are set on the Worker.

## Use

```bash
pnpm install
pnpm dev                     # http://localhost:4168; local secrets in .dev.vars (SESSION_SECRET, DEV_SIGNIN=1, DEV_MAIL=console)
pnpm mkit deploy --dry-run    # build everything; upload nothing (the sandbox image needs Docker: DOCKER_HOST=ssh://<host> if not local)
pnpm mkit deploy              # migrate both databases, build, upload; refuses uncommitted changes and placeholder database ids
pnpm mkit wr -- <args>        # wrangler, with this repo's .envrc and the merged Worker config
```

Everything `mkit` generates goes in `.mkit/`, which ignores itself.

## Status

Live at [edit.hccs.dev] since 2026-12-25. Standing it up took, in HCCS's Cloudflare account:

1. ✅ An account-owned API token for this repo's `.envrc` ("hudcostreets/mis deploy"), as make-it-so's README lists: Workers Scripts, D1, Workers R2 Storage, Containers and Cloudchamber edit, and Account Settings read, on the account; Workers Routes edit and Zone read on `hccs.dev`.
2. ✅ The Workers Paid plan (for containers): HCCS is on it.
3. ✅ The D1 databases `make-it-so-auth` and `make-it-so` (ids in `wrangler.jsonc`) and the R2 bucket `make-it-so-uploads`, made with `pnpm mkit wr -- d1 create …` and `pnpm mkit wr -- r2 bucket create …`.
4. ✅ Email Sending for `edit.hccs.dev`, so sign-in codes can go out: its records (`cf-bounce.edit.hccs.dev`, `cf-bounce._domainkey.edit.hccs.dev`, `_dmarc.edit.hccs.dev`) are all under `edit.`. Emailed codes let members without `@hudcostreets.org` addresses sign in (step 6 adds Google sign-in beside them); either way, an admin adds each member to the allowlist.
5. ✅ `pnpm mkit deploy` (first: version `9165df4e`), then the Worker secrets, each piped to `pnpm mkit wr -- secret put <name>`:
   - `SESSION_SECRET`: random, generated in place.
   - `ANTHROPIC_API_KEY`: a stopgap key from Ryan's own Anthropic organization (`hccs-make-it-so`, expires 2027-12-25), until HCCS has its own.
   - `GITHUB_TOKEN`: Ryan's fine-grained token "hccs make-it-so (edit.hccs.dev)", with Contents and Pull requests write on `hudcostreets/www-dev` only (expires 2027-12-27, the org's longest).
6. ✅ "Sign in with HCCS" through [login.hccs.dev] (Google, `@hudcostreets.org` accounts), beside the emailed codes: `loginHost` in `make-it-so.jsonc` (make-it-so `63fa91a`+). Its client `hccs-edit` is registered on the broker (callback `https://edit.hccs.dev/auth/login/callback`; re-register for `edit.hudcostreets.org` after the DNS move), and `LOGIN_CLIENT_SECRET` went straight from `oa-client.mjs create` (in `hudcostreets/auth`) to the Worker, never printed. Rotate it the same way, with `oa-client.mjs rotate hccs-edit`. Deployed 2026-12-26 (version `1fabc949`, make-it-so `bb4ba65`).

To upgrade make-it-so: change its SHA in `package.json`, `pnpm install`, then `pnpm exec mkit lock` (pins its dependencies to make-it-so's own lockfile, as `overrides` in `pnpm-workspace.yaml`) and `pnpm install` again. Commit all three files. `mkit deploy` refuses a dependency drift.

[make-it-so]: https://github.com/runsascoded/make-it-so
[deploying]: https://github.com/runsascoded/make-it-so#deploying
[www]: https://new.hccs.dev
[edit.hccs.dev]: https://edit.hccs.dev
[login.hccs.dev]: https://login.hccs.dev
