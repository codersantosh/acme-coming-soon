# AGENTS.md

Guidance for OpenCode sessions in this repo. Acme Coming Soon and
Maintenance Mode Page puts the site into maintenance mode with a designed
coming-soon page. Settings live in the single `ACME_COMING_SOON_OPTION_NAME`
option via `acme_coming_soon_get_options()`; partial updates are merged and
validated centrally in the settings API — keep that behavior.

## Build & verify

- JS/Sass assets build via the npm scripts in `package.json`; keep build
  artifacts generated, not hand-edited.
- Tests: `vendor/bin/phpunit` (PHPUnit suite, `tests/`). CI
  (`.github/workflows/ci.yml`) runs lint + tests + version-parity checks;
  `runtime.yml` is a reusable workflow_call smoke harness.
- Floors: `Requires at least: 7.0`, `Requires PHP: 8.3` — do not lower in a
  patch. Text domain is the slug `acme-coming-soon`.
- Plugin Check: shipped-code errors must be 0. Dev-only files (dotfiles,
  `phpunit.xml.dist`/`phpcs.xml.dist`, `vendor/`, local `deploy/` staging)
  are not shipped — delete local staging leftovers instead of chasing
  dev-tree findings.

## Releasing a version — EXPECTED_VERSION sweep (easy to miss)

This repo hardcodes the expected version in **all three workflows**
(`EXPECTED_VERSION` in `ci.yml`, `deploy.yml`, `runtime.yml`, plus exact-tag
validation strings in `deploy.yml`). A version bump must sweep every one of
them, plus: `acme-coming-soon.php` (`Version:` header +
`ACME_COMING_SOON_VERSION`), `package.json` (+ lockfile roots via
`npm version X.Y.Z --no-git-tag-version`), `readme.txt` (`Stable tag:`,
`Tested up to:`, and the **only-current-entry** changelog block — older
entries live in `changelog.txt`; `tests/MetadataTest.php` enforces exactly
one version heading in readme.txt), `readme.md` (`**Version:**` line), and
`tests/bootstrap.php` + `tests/MetadataTest.php` version assertions
(including regex literals).

Release flow: branch `fix/X.Y.Z-hotfix` → PR → merge to `main` first, then
tag `vX.Y.Z` on a `main` commit. Deploy is release-triggered: publish a
non-prerelease GitHub Release (`wordpress-org` environment with custom
branch policies + `v*` tag policy; `SVN_USERNAME`/`SVN_PASSWORD` are
**repo-level** secrets in this repo). Dry-runs (`workflow_dispatch`,
`ref=<tag>`, `dry_run=true`) never commit to SVN. **Attach the built ZIP +
`.sha256` to the Release** — the deploy job downloads the asset from the
Release.
