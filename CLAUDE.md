# CLAUDE.md

This file guides Claude Code (claude.ai/code) when working in this repository.
[AGENTS.md](AGENTS.md) covers how to ask fallow a question and what its configuration here means.

diffpack-proxy is a Cloudflare Worker in TypeScript that fetches Packagist metadata, Composer
archives and pkg.go.dev's Go module search for the diffpack app and adds CORS headers. It streams bytes only. The only thing it
stores itself is today's request count; on a custom domain it also keeps answers of up to 5 MB in
Cloudflare's per-data-centre cache (see "Edge cache" in docs/contract.md).
Its HTTP interface is [docs/contract.md](docs/contract.md): the app (`VITE_DIFFPACK_PROXY_ORIGIN`)
and the wasm engine (`set_proxy_origin`) are its clients, so a change to a route, a header or an
error code is a breaking change for both. Change the contract first, then the code.

## Commands

Bun installs packages and runs the scripts. Lint, format and test run through Vite+ (`vp`, from
the `vite-plus` dev dependency), configured in the `lint`, `fmt` and `plugins` blocks of
`vite.config.ts`. Vite+, Wrangler and the Vitest plugin need Node `^22.18.0`, `^24.11.0` or `>=26`.

```bash
bun install                 # also turns on the Husky pre-commit hook
bun run dev                 # wrangler dev on :8787
bun run typecheck           # tsc, strict
bun run lint                # vp lint (Oxlint), warnings fail too
bun run lint:fix            # vp lint, applies its safe fixes
bun run format              # vp fmt (Oxfmt), rewrites files
bun run format:check        # vp fmt, check only
bun run test                # vp test (Vitest) inside workerd, offline
bun run deploy              # wrangler deploy (CI deploys; see docs/operations.md)
bunx fallow                 # dead code, duplication, health and boundaries (.fallowrc.jsonc)
bunx fallow security        # security candidates, triaged in docs/security-candidates.md
bun run badge               # regenerate .github/badges/fallow-health.svg when the score moves
scripts/smoke.sh <origin>   # live checks against a running proxy, network needed
```

The pre-commit hook runs typecheck, lint, format, test, then `fallow audit` against the branch's
upstream. For agents, `.claude/hooks/fallow-gate.sh` runs the same audit before every `git commit`
and `git push`, and `--no-verify` does not skip it. CI (`.github/workflows/ci.yml`) runs the hook's
checks plus shellcheck and `bun run check:badge` on pull requests to `development` and `main`, from
a frozen lockfile. Pull requests also get the `fallow audit (PR gate)` job, which fails on new
findings and on a newly reachable security candidate. Pushes to `development` run CI too, for the
`fallow (full repo)` job: the whole repo, a type-aware dead-code pass and the health grade. Pull
requests also get the `conventional commits` job, which fails on a commit message that is not a
Conventional Commit, and pull requests to `main` get `main source is development`
(`.github/workflows/main-source.yml`), which fails unless the pull request comes from `development`.
Every push to `main` runs `.github/workflows/deploy.yml`: the CI checks, `wrangler deploy`, the smoke
test against the deployed address, then semantic-release, which tags the release and writes its
notes (see "Releases" in docs/operations.md). CI and deploy share their setup steps through
`.github/actions/setup`. If a change moves the health score, run `bun run badge` and commit the SVG.

## Layout

- `src/index.ts`: the Worker entry point. It only wires real dependencies into factories.
- `src/daily-quota.ts`: the `DailyQuota` Durable Object, the one counter of today's requests.
  `src/lib/quota-guard.ts` asks it for a ticket on every counted request.
- `src/lib/`: pure modules that take their side effects as parameters, for example
  `createProxy(…)`, so tests can pass stubs. They import nothing outside `src/lib/`, and fallow's
  boundary rules fail the commit if one does.
- `src/lib/upstream.ts`: the only module that calls `fetch`. It applies the contract's upstream
  rules (User-Agent, no forwarded headers, redirects by hand, timeout, error mapping) for every
  route.
- `src/lib/edge-cache.ts`: builds the answer of the p2, archive and Go search routes from upstream, through
  Cloudflare's cache on a custom domain and straight through on `workers.dev`.
- `src/lib/errors.ts`: builds every error answer (the JSON body and the `Diffpack-Proxy-Error`
  header). Reuse it for new error codes.
- `test/`: Vitest tests through `@cloudflare/vitest-plugin`. They call the Worker through the
  runtime (`exports.default.fetch` from `cloudflare:workers`), the same seam a browser hits.
  `vite.config.ts` sets `DAILY_REQUEST_BUDGET` to 3, and `test/support/quota.ts` gives each
  test proxy a fresh counter, so tests never share a count.
- `wrangler.jsonc`: no `routes`, so the Worker deploys to `workers.dev`. Observability is off.

The Worker runs on Cloudflare's runtime, not on Bun, so `src/` must not use `Bun.*` or Node-only
APIs.

## Code style

- Write self-explaining code in Clean Code style: intention-revealing names, small functions that
  do one thing, named constants and types instead of magic values, and a well-named helper instead
  of a block that needs explaining.
- Add no new comments, doc comments included. If code seems to need one, rename or restructure it
  until it does not. The why behind a change goes in the commit message or the PR description.
- Existing comments: keep them true when you change the code they describe, and delete them once
  the code makes them redundant.
- The one exception is a reason a tool requires, such as the explanation after an
  `oxlint-disable-next-line`.
- Write tests first, at the public seam (the Worker's fetch handler), and only enough code to make
  each one pass.

## Git workflow

- Branch from the latest `development` and open pull requests against it. `main` only takes
  pull requests from `development`, merged with a merge commit, and only `main` deploys, so a merge
  into `development` is not live yet. Renovate opens its pull requests against `development` too.
- A deployed merge into `main` with a `feat`, `fix`, `perf` or `revert` commit gets a version, a
  `v*` tag and a GitHub release, worked out from the commit types since the last tag.
  `package.json`'s version is not the release number.
- Use short, meaningful branch names (`feat/…`, `fix/…`, `chore/…`).
- Make small, independent commits with Conventional Commits: a short imperative header, a blank
  line, and a brief body explaining why. Write each body paragraph as one line. CI fails a pull
  request with a commit that does not follow the format, since the release reads its version and
  notes from them.
- Add no AI attribution to commits or pull requests. The `commit-msg` hook and the
  `conventional commits` CI job reject it, and branches named `claude/…` too (`scripts/check-attribution.sh`).
- Never commit Cloudflare account IDs, tokens or other secrets. Local secrets go in `.dev.vars`,
  which git ignores.
