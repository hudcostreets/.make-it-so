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

Built and checked locally (`pnpm dev`, `pnpm mkit deploy --dry-run`). Not yet deployed. Standing it up at edit.hccs.dev takes, in HCCS's Cloudflare account:

1. ✅ An account-owned API token for this repo's `.envrc` ("hudcostreets/mis deploy"), as make-it-so's README lists: Workers Scripts, D1, Workers R2 Storage, Containers and Cloudchamber edit, and Account Settings read, on the account; Workers Routes edit and Zone read on `hccs.dev`.
2. ✅ The Workers Paid plan (for containers): HCCS is on it.
3. ✅ The D1 databases `make-it-so-auth` and `make-it-so` (ids in `wrangler.jsonc`) and the R2 bucket `make-it-so-uploads`, made with `pnpm mkit wr -- d1 create …` and `pnpm mkit wr -- r2 bucket create …`.
4. ✅ Email Sending for `edit.hccs.dev`, so sign-in codes can go out: its records (`cf-bounce.edit.hccs.dev`, `cf-bounce._domainkey.edit.hccs.dev`, `_dmarc.edit.hccs.dev`) are all under `edit.`. Sign-in is by emailed code, so members needn't have `@hudcostreets.org` addresses; an admin adds each one to the allowlist.
5. `pnpm mkit deploy`, then `pnpm mkit wr -- secret put SESSION_SECRET` (and `ANTHROPIC_API_KEY`, `GITHUB_TOKEN`).

To upgrade make-it-so: change its SHA in `package.json`, `pnpm install`, then `pnpm exec mkit lock` (pins its dependencies to make-it-so's own lockfile, as `overrides` in `pnpm-workspace.yaml`) and `pnpm install` again. Commit all three files. `mkit deploy` refuses a dependency drift.

[make-it-so]: https://github.com/runsascoded/make-it-so
[deploying]: https://github.com/runsascoded/make-it-so#deploying
[www]: https://new.hccs.dev
