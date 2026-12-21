# AGENTS.md

## Sadr

### Build and test
- `uv run python -m unittest` runs the stdlib test suite in `tests/`. It uses no network: `tests/test_degradation.py` runs `build.main()` against a fake `urlopen`, breaks each source in turn (timeout, DNS, 5xx, malformed body, missing key) and checks the rest of the page survives. Add a case there for any new source.
- The other check is that the page builds: `uv sync --locked`, then `HV_LAT=32.78 HV_LON=-96.80 HV_CITY=Test HV_TIMEZONE=America/Chicago uv run python build.py` with `ANTHROPIC_API_KEY`, `PUSHOVER_API_KEY` and `PUSHOVER_USER_KEY` unset. It passes when it exits 0 and prints `[build] wrote .../dist/index.html`.
- Every build, local ones included, reads `https://reveille.pid1.space/last-good.json` (read-only) for the previous build's data and writes a new one to `dist/`. Set `REVEILLE_LAST_GOOD_URL` to point it elsewhere. `lastgood.py` holds the per-section cutoffs.
- Without those keys, `build.py` only reads public APIs, skips the AI summary and sends no push notification. With both `PUSHOVER_*` keys set, it sends a push, so never set them in a check.
- `node --check infra/cloudflare/worker.js` checks that the trigger Worker parses.
- `npm ci --prefix .github/wrangler`, then `npm exec --prefix .github/wrangler --no -- wrangler deploy --dry-run` at the repo root after the build, and `npm exec --prefix ../../.github/wrangler --no -- wrangler deploy --dry-run` in `infra/cloudflare/`, checks both fallback deploy configs without deploying.
- `npm ci --prefix .github/wrangler` with npm 11.20.0 or 11.21.3 prints an `install-scripts` warning for the postinstall scripts of esbuild and workerd. It still exits 0, and the wrangler `deploy --dry-run` checks still pass.
- Never run `wrangler deploy` without `--dry-run`, or `scripts/trigger-build.sh`. Both start a production deploy.
- `node --test infra/full/test/*.test.js` tests the reveille-full Worker. `npm exec --prefix .github/wrangler --no-install -- wrangler deploy --dry-run` in `infra/full/` checks its config.
- In `listener/`: `uv sync --locked`, then `uv run python -m unittest discover -s tests`. Never run the listener against NWWS-OI anywhere but the NAS: the account allows one connection. Use `python -m nwws_listener replay <files>` instead.
- `docker build listener/` builds the NAS image. `docker run --rm -e HOME_LAT=33.09 -e HOME_LON=-97.06 IMAGE python -m nwws_listener replay /app/fixtures/*.txt` checks it. Replay sets DRY_RUN, needs HOME_LAT and HOME_LON, and reads api.weather.gov.

### Toolchain
- uv manages the Python project. `pyproject.toml` sets `exclude-newer = "7 days"` under `[tool.uv]`, and `uv.lock` is committed.
- uv installs a managed CPython for the `3.15` in `.python-version`. The uv release decides the patch version: uv 0.13.5 installs 3.15.1, uv 0.13.7 to 0.13.10 and uv 0.13.13 install 3.15.2, and uv 0.13.15 installs 3.15.3.
- `.github/wrangler/package.json` overrides ws to `^8.23.1` while it pins wrangler 4.170.0 or earlier, because that miniflare pins ws 8.21.0 (GHSA-37g9-w4hg-h9qr). Wrangler 4.171.0 and later lock ws 8.23.1, which fixes the advisory, so the override goes with that upgrade.

### Deploys outside CI
- `.github/workflows/full.yml` deploys the `reveille-full` Worker from `infra/full/` on pushes to main, and copies HV_LAT, HV_LON and the Pushover keys into its secrets.
- `.github/workflows/listener.yml` publishes `ghcr.io/pid1/reveille-listener`; the Unraid NAS runs it from `listener/unraid/my-reveille-listener.xml`.
- Cloudflare Workers Builds builds and deploys the `reveille` Worker on every push to main and on the deploy hook. The README gives the build command as `uv sync --frozen && uv run python build.py` and the deploy command as `npm ci --prefix .github/wrangler && npm exec --prefix .github/wrangler --no -- wrangler deploy`. Cloudflare's own uv and npm run them, at the build image's versions. The deploy commands of both Workers install wrangler from `.github/wrangler/package-lock.json`, so a bump there reaches Cloudflare with no dashboard change.
- Cloudflare Workers Builds deploys the `reveille-trigger` Worker from root directory `/infra/cloudflare`. docs/scheduling.md gives the deploy command, which runs the same locked wrangler and tags the version with the checked-out commit.
- build.yml, full.yml and trigger-fallback.yml install the Node release in their `node-version` input with a pinned `actions/setup-node` step, then install wrangler from `.github/wrangler/package-lock.json` with `npm ci`. Node 26.13.1 ships npm 11.20.0, and Node 26.15.0 ships npm 11.21.3. Both npm releases read `min-release-age` and refuse downloads with `npm exec --no`. The `engines` field of the locked wrangler sets the Node floor: 22.12.0 for wrangler 4.169.1, and 22.19.0 for wrangler 4.173.1.
