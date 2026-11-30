# download-stats

Download counts for FrightWorks releases, per file and per version. Public repo `FrightWorks/download-stats`.
Python 3, standard library only. `README.md` has the full description of the options and the output; read it first.

## Context
- The live page is https://frightworks.dev/stats/ (built by the `FrightWorks-site` repo). It reads
  https://frightworks.dev/stats.json, which the FrightWorks web VM regenerates every 5 minutes with `dashboard.py`
  (`--cache --prune`, systemd timer). The VM is set up from the `frightworks-infra` repo (`docs/10-stats.md`).
- Snapshots live only on the VM since 2026-11-27. `data/` here holds the GitHub Actions snapshots from 2026-11-12 to
  2026-11-27 that seeded it; leave them as history and don't add new ones.
- `asset-types.json` reaches the VM by itself from `main` (checked at most hourly) as long as it's valid and every
  rule's `type` is one the VM already knows. A change to `dashboard.py`, or a rule with a new `type`, only reaches the
  VM when it's installed again from `frightworks-infra`: say so in the PR.

## Rules
- `stats.json` is read by the site at build time and in the browser: keep existing fields stable. If a field has to
  change meaning or go away, bump `DATA_SCHEMA` in `dashboard.py` and update the site to match.
- Standard library only: the VM runs it with the system Python, no virtualenv.
- Never commit a token. `GITHUB_TOKEN` comes from the environment; `gh` uses its own login.
- `output/`, `STATS.md` and `__pycache__/` are local run output (git-ignored).
- Git: branch per change, PR to `main`. Identity Loneranger419 / therider@unmarkedrider.com, no Claude attribution.

## Commands
- Run: `python dashboard.py` (writes `output/index.html`, `STATS.md`, `output/stats.json` and a snapshot in `data/`;
  pass `--data-dir` somewhere else for a test run so `data/` stays unchanged).
- Tests: `python -m unittest discover -s tests`.
