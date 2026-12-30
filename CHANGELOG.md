# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.16] - 2026-12-29

### Security

- Move the `aws-backup-base` pin from 1.2.4 to 1.2.5, which builds
  supercronic with Go 1.27.5. This fixes CVE-2026-97044, CVE-2026-97047,
  CVE-2026-97048, CVE-2026-97049, CVE-2026-97050 and CVE-2026-97053 in
  the Go standard library. The v1.0.15 tag's scan failed on them, so
  v1.0.15 was never published.
- Record `docutils` 0.16 CVE-2026-144963 (GHSA-c3cf-rq9c-2hg9) in
  `.scoutignore`, `.grype.yaml` and `SECURITY.md`, accepted by the owner
  on 2026-12-29. AL2023 has no fixed build, `awscli-2` requires docutils
  below 0.20, and the AWS CLI uses docutils only to render `aws help`.

### Changed

- `build` and `test/staging` regenerated with hadolint v2.15.0, Trivy
  0.71.2 and bats-kcov 1.0.6; Stage 4b regenerated so Grype gates the
  build.
- `Dockerfile`: a numeric `USER` and a reasoned DL3064 ignore, for
  hadolint v2.15.0.

## [1.0.15] - 2026-12-07

### Security

- Move the `aws-backup-base` pin from 1.2.3 to 1.2.4. 1.2.4 only
  regenerates `aws-backup-base`'s own build/CI tooling; no AL2023,
  supercronic, or package change, so this repo's scan findings are
  unaffected.
- Add the missing `.scoutignore` file, listing the urllib3/idna/lvm2
  findings already documented in `SECURITY.md`'s "Open Vulnerabilities"
  table. Without it, `build`'s Stage 4c gate treated every reviewed
  HIGH/CRITICAL Scout finding as unreviewed and failed the build.

### Fixed

- `test/run-all`: stop running `bats --recursive test`, which also ran
  stray `.bats` files under the gitignored `test/.attic/` scratch
  directory, making the result depend on untracked files instead of the
  commit. Now lists `.bats` files explicitly, pruning hidden
  directories.
- `test/run-all`: retry the bats container's package install (3
  attempts, 5 seconds apart) instead of failing the whole run silently
  on one transient mirror error.
- `test/staging`: regenerated from the current generator template,
  restoring fixes that had only existed as hand edits to the previously
  frozen file — the `SYNOPSIS`/`--help` block, resolving the Trivy
  ignorefile from the repo root, applying `.grype.yaml` to the Grype
  advisory, filtering Dive's inefficient-file rows below
  `DIVE_MIN_WASTED_BYTES`, bounding the Docker Scout advisory with
  `SCOUT_TIMEOUT_SECONDS`, and shellcheck-clean positional parsing — plus
  a bounded-timeout SSH reachability probe so a configured but
  unreachable host skips the live tests instead of hanging or failing
  them.

### Changed

- `build`, `.github/workflows/ci.yml`, and the managed
  `include/logging`/`include/logging.md` regenerated from the current
  generator: the unpinned-clone `graudit` security advisory stage is
  removed; a failing gating scan (Trivy, Scout) defers its exit so the
  remaining scans/advisories still run while the build still fails and
  refuses to push; Stage 3d passes `IMAGE` to `test/staging` so it tests
  the image just built; Docker Scout gating is restricted to
  critical/high findings and honors the new reviewed-finding allowlist.

## [1.0.14] - 2026-11-16

### Security

- Run every `dnf install`/`upgrade`/`reinstall` in the `Dockerfile` with
  `--releasever=latest`. AL2023 locks dnf to the base image's release, so
  the previous targeted `dnf upgrade` could not reach newer fixes. The
  targeted package list was replaced by a full `dnf upgrade`.
- Move the `aws-backup-base` pin from 1.1.9 (`sha256:a9cd5e66...3193c70a4`)
  to 1.2.3 (`sha256:dc4c176e...b2b14852`), whose `supercronic` v0.2.49 is
  built with Go 1.27.4, resolving Grype finding GO-2026-6859.
- Together these clear 172 gating Trivy HIGH findings without suppression:
  160 AL2023 OS-package findings (including `curl-minimal`) and 12
  `supercronic` Go stdlib findings.
- Stop installing pip packages (`cryptography`, `urllib3`, `wheel`, `zipp`,
  `pip`) and `python3-pip`. `/usr/bin/aws` runs as `python3 -s` and never
  sees `/usr/local`, and no script runs `python3`, so the pip-managed
  `urllib3` 2.6.3 copy protected nothing while carrying four HIGH findings
  whose fix requires Python >= 3.10.
- Remove `perl`, which nothing at runtime uses, and the `python3-setuptools`,
  `python3-setuptools-wheel`, and `python3-pip-wheel` RPMs. A build-time
  `aws --version` check guards the AWS CLI.
- Together these cut Docker Scout from 0C 60H 202M 2L to 0C 7H 6M 0L.
  The remaining findings are AL2023 backport false positives
  (`python3-urllib3` 1.25.10, `python3-idna` 2.10, `lvm2`).
- Remove every now-dead Trivy and Grype suppression. Trivy needs none;
  Grype keeps only `GHSA-q2q7-5pp4-w6pg`, which AL2023 rates
  "Not Affected". Documented in `SECURITY.md`.
- Add static `Dockerfile` regression tests for `--releasever=latest`, the
  digest-pinned base image, perl removal, the absence of pip installs, and
  the `aws --version` guard.

### Fixed

- `build` retries the Trivy DB download three times, 15 seconds apart,
  and the gating scan stops with a clear "no Trivy vulnerability DB is
  cached" error instead of Trivy's `--skip-db-update cannot be specified
  on the first run` when every download attempt fails.

## [1.0.13] - 2026-08-02

### Security

- Investigated bumping `Dockerfile` pip pins `urllib3>=2.6.3` → `2.7.0` and
  `pip>=26.0.1` → `26.1.2` to resolve `CVE-2026-44431`/`CVE-2026-44432`
  (HIGH) and pending pip GHSAs. **Reverted after a direct rebuild failed**:
  both `urllib3 2.7.0` and `pip 26.1.2`/`26.1` require Python >= 3.10 (per
  PyPI release metadata), while this image's base (`aws-backup-base`,
  AL2023) ships Python 3.9, so neither package is installable here.
  `pip>=26.0.1` (the prior pin, last release supporting Python 3.9) is kept
  unchanged. Documented this Python-version ceiling in `SECURITY.md` as the
  actual root cause of the open `urllib3` finding, rather than assuming it
  was fixable with a version bump.
- Documented two new open HIGH findings in `SECURITY.md`: AL2023 RPM-managed
  `urllib3` (`python3-urllib3`, still `1.25.10`) carrying `CVE-2026-21441`,
  `CVE-2025-66471`, `CVE-2025-66418`, `CVE-2021-33503`, `CVE-2026-44431`,
  `CVE-2023-43804`; and RPM-managed `setuptools` (`python3-setuptools`,
  still `59.6.0`) carrying `CVE-2022-40897`, `CVE-2025-47273`,
  `CVE-2024-6345`. No AL2023 package fix is available for either yet
  (verified via `dnf check-update`), and forcibly overwriting the
  RPM-tracked files was assessed as unsafe given `aws` (AWS CLI v2) actually
  resolves its Python dependencies from these RPM-managed paths — see the
  new "AWS CLI Python Isolation" note in `SECURITY.md`.
- Reviewed and re-confirmed no available fix for the previously documented
  `glib2`/`libacl`/`python3` AL2023 CVE batch; bumped review date.
- Created `.grype.yaml` so Grype's advisory suppression actually takes
  effect: `build`'s Grype stage only ever read `.grype.yaml` (native config
  format), but only `.grypeignore` (plain CVE list, unreferenced anywhere
  in the repo) existed, so no Grype suppression was functioning. Ported
  `.grypeignore`'s entries into `.grype.yaml` and added suppressions for the
  HIGH findings above plus the MEDIUM/LOW RPM-copy findings (no SECURITY.md
  entries for MEDIUM/LOW, per policy) and the `/usr/local` `pip 26.0.1`
  MEDIUM GHSAs (`GHSA-wf93-45jw-7689`, `GHSA-jp4c-xjxw-mgf9`) and their
  vendored `pygments` finding (`GHSA-mrwq-x4v8-fh7p`) — all blocked by the
  same Python 3.10 floor as the Dockerfile bump above. `.grypeignore` is
  retained as a human-readable manifest. Verified with a full local rebuild:
  Trivy gating scan passes with 0 vulnerabilities; Grype reports 0
  unsuppressed findings.
- Reviewed CVE status and mirrored the glib2/libacl/python3 AL2023 batch
  (`CVE-2026-58010`–`CVE-2026-58016`, `CVE-2026-54369`, `CVE-2026-54370`,
  `CVE-2026-0864`, `CVE-2026-11940`, `CVE-2026-11972`, `CVE-2026-3276`,
  `CVE-2026-9669`) into this repo's own `.trivyignore`/`SECURITY.md`.
  These were already suppressed in `aws-backup-base`'s own `.trivyignore`
  (reviewed 2026-07-21) but not previously mirrored here; suppression is
  a scan-time parameter, not inherited from the base image. No dependency
  or code changes.

### Fixed

- `test/staging`'s Trivy scan mounted its ignorefile at a fixed
  `.trivyignore` destination regardless of the configured source file's
  name, silently forcing Trivy to parse `.trivyignore.yaml` (this repo's
  actual, actively suppressed ignorefile) as a plain CVE list instead of
  YAML. Every suppression in it was therefore ignored during staging
  runs, surfacing as 19 unfixed HIGH findings in
  `test_staging_trivy_scan` (the glib2/libacl/python3/python3-libs batch
  already suppressed and documented above), despite `build`'s own
  gating Trivy stage reporting 0 vulnerabilities against the same
  image. Fixed by defaulting to `.trivyignore.yaml` and mounting it with
  its extension preserved, matching the corrected logic already present
  in `src/build/generate`'s `write_test_staging()` template.

## [1.0.12] - 2026-07-11

### Fixed

- `Dockerfile` base image pin now references published
  `aws-backup-base` digest `sha256:a9cd5e66...3193c70a4`.
  This resolves CI build failures caused by the previously pinned
  digest (`sha256:8ec7c8f3...c57243ad`) no longer existing in Docker Hub.

## [1.0.11] - 2026-07-11

### Changed

- `src/common-functions` now sources generator-managed includes
  (`include/logging` and `include/path`) while preserving legacy
  compatibility wrappers (`is_true`, `is_false`, and
  `touch_healthcheck_startup_marker`). This keeps existing script and
  test call sites stable while removing duplicated helper
  implementations.
- `Dockerfile` now copies `include/logging` and `include/path` into
  `/usr/local/include/` at image build time, so shared helper loading
  works inside the runtime container the same way it does in host-side
  tests.

### Added

- Generator-managed `include/path` helper include to align with the
  current citrus build-template model.

## [1.0.10] - 2026-07-10

### Fixed

- `run_scheduler()` now touches `HEALTHCHECK_STARTUP_FILE` before handing
  off to supercronic, so `healthcheck`'s startup-grace-period logic
  actually has a marker to read. Previously the grace-period branch was
  dead code: every fresh deployment reported unhealthy until the first
  scheduled backup completed, which can be a full cron period away.
  Found live on citrus-2's production deployment.
- `build`'s Trivy scan mounted `.trivyignore.yaml` at a fixed
  `/.trivyignore` container path with no extension, causing Trivy to
  silently parse its YAML content as the plain-text ignorefile format
  and match nothing. Every already-documented exception in
  `.trivyignore.yaml` had no effect. Fixed by preserving the source
  file's extension in the mount destination.

### Security

- Bumped the `aws-backup-base` dependency to v1.1.8 (digest
  `sha256:4c8e839b...464c66a`), which refreshes a month-stale
  `amazonlinux:2023` digest pin and clears 65+ unfixed HIGH CVEs.
  Combined with the ignorefile fix above, a full Trivy/Grype/Scout scan
  now passes cleanly.

## [1.0.9] - 2026-06-09

### Fixed

- Complete `.trivyignore.yaml` with CVE-2026-33845 (gnutls) and four libsolv
  CVEs (48863, 48864, 9149, 9150) that were reported as fixed after initial
  1.0.8 preparation but before packages became available in AL2023 mirrors
- Correct CHANGELOG base image digest reference from `sha256:189f8f99...affaf77`
  to `sha256:6e620e3a...e70181d` (the pushed registry digest)

## [1.0.8] - 2026-06-09

### Fixed

- Upgrade pip from 21.3.1 to 26.0.1 in Dockerfile using `--ignore-installed`
  overlay to resolve pip CVE-2023-5752 and related HIGH/MEDIUM findings
  without conflicting with RPM-managed base package
- Pin `aws-backup-base` to digest `sha256:6e620e3a...e70181d` (rebuilt with
  Go 1.26.4) to resolve supercronic Go stdlib CVE-2026-42504
- Extend `.trivyignore` with gnutls CVE-2026-33845 and libsolv CVEs
  (48863, 48864, 9149, 9150) pending AL2023 package availability
- Extend `.trivyignore.yaml` with structured YAML suppressions for all newly
  suppressed CVEs (gnutls, libsolv, urllib3, supercronic Go stdlib) with
  rationale statements and expiration dates for audit trail
- Update `SECURITY.md` with 2026-06-09 review date and categorized remaining
  HIGH findings (urllib3 2.7.0 unpublished, AL2023 package lag, Scout feed
  issues)

### Added

- `.grypeignore` file to suppress fixed Go stdlib CVE-2026-42504 in Grype
  advisory scans
- Grype advisory filtering in `test/staging` to honor `.grypeignore` when
  present; output filtered through `grep -F -v` before display
- Scout advisory timeout handling in `test/staging` with 180s default limit;
  prevents indefinite hangs on Scout feed issues

### Changed

- Replace `gitleaks` advisory scan with three new advisory types in `build`:
  `churn` (code-maat revision analysis), `metrics` (scc code statistics),
  and `security` (graudit pattern scan)
- Change direct `docker run` calls to `run docker run` in `build` for
  consistent dry-run behavior across lint, test, and advisory stages
- Move `write_build_report` call outside conditional in test stage to ensure
  report is always written regardless of dry-run state
- Remove version metadata comments from `build` script header

## [1.0.7] - 2026-05-05

### Added

- Gitleaks CI workflow (`.github/workflows/gitleaks-ci.yml`) scans the
  repository for leaked secrets on every push and pull request
- `gitleaks` advisement in `build` script (`--advise gitleaks`, Stage 5e);
  non-gating, advisory only

### Changed

- Bump tool image versions in `build` and `test/staging`: `grype` v0.87.0 →
  v0.112.0, `trivy` 0.62.1 → 0.70.0, `hadolint` v2.12.0 → v2.14.0,
  `shellcheck` v0.10.0 → v0.11.0
- Filter small inefficient-file entries from Dive advisory output in
  `test/staging`; entries below `DIVE_MIN_WASTED_BYTES` (default 1 MB) are
  suppressed to reduce noise

## [1.0.6] - 2026-05-02

### Fixed

- Guard `s3api head-bucket` pre-flight with `! is_true "${DRYRUN:-false}"` so
  dryrun-only staging tests (`test_staging_backup_downloads_config`,
  `test_staging_backup_xml_has_expected_fields`) pass without live S3
  credentials; the bucket check is unnecessary before `aws s3 mv --dryrun`
- Populate `.trivyignore.yaml` with six AL2023 CVEs whose fix versions are
  identified by Trivy but not yet in the package repos — CVE-2026-4046
  (glibc), CVE-2026-3644/4224/4786/6100 (python3/cpython), CVE-2026-35385
  (openssh); fixes gating CI Trivy scan failure
- Mount `.trivyignore` into the Trivy container in `build` (Stage 4) and
  `test/staging` so locally suppressed CVEs are also suppressed in the
  local build pipeline
- Add `bats_require_minimum_version 1.5.0` to `test/13-source-coverage.bats`
  and convert three `run` calls to `run -127` to suppress BW02 warnings and
  assert the expected exec-failure exit code explicitly

## [1.0.5] - 2026-04-27

### Changed

- Migrate base image from Alpine to Amazon Linux 2023 (AL2023); replace
  `apk` with `dnf`; switch runtime packages to AL2023 equivalents
- Switch Dependabot schedule from weekly to daily

### Fixed

- Staging test: accept `DRYRUN` as alias for `AWS_DRYRUN` environment
  variable

## [1.0.4] - 2026-04-26

### Changed

- Bump `actions/checkout` v4 → v6.0.2 (addresses Dependabot PR #1)
- Bump `actions/download-artifact` v4 → v8.0.1 (addresses Dependabot PR #2)

## [1.0.3] - 2026-04-26

### Fixed

- `ci.yml` test job: mount Docker socket and install `docker-cli` so bats
  can run nested `docker run` calls (Docker-in-Docker via host socket).
  Mount source at `$PWD:$PWD` so nested volume paths resolve correctly on
  the host daemon; previously the `/code` alias broke inner volume mounts.

## [1.0.2] - 2026-04-26

### Fixed

- Remove `chmod +x test/bin/*` from `setup()` in 9 test files; the CI bats
  container mounts the repo read-only and `chmod` fails on a read-only
  filesystem. All `test/bin/` stubs are committed as `100755` so the call
  was redundant.

## [1.0.1] - 2026-04-25

### Fixed

- Bump supercronic v0.2.44 → v0.2.45 (Go ≥1.26.2); resolves CVE-2026-32280,
  CVE-2026-32281, CVE-2026-32282, CVE-2026-32283, CVE-2026-33810 (High)
- Add pip upgrade step: `cryptography≥46.0.5`, `urllib3≥2.6.3`,
  `wheel≥0.46.2`, `pip≥25.3`, `zipp≥3.19.1`; resolves CVE-2026-26007,
  CVE-2026-21441, CVE-2025-66471, CVE-2025-66418, CVE-2026-24049,
  CVE-2025-8869, CVE-2024-5569 (High/Medium)
- Trivy gating scan: 0 vulnerabilities

### Added

- `test/staging`: add `test_staging_cron_startup` — credential-free test
  that verifies the container stays running in scheduler mode and the
  crontab file is correctly written (catches Alpine `/var/spool/cron/crontabs`
  symlink permission bug)

### Removed

- `release-please.yml`, `.release-please-manifest.json`,
  `release-please-config.json` — versioning done by hand

### Changed

- Pin `shared-github-workflows` CI ref from `@main` to `@v1`
- Clear `.trivyignore` and `.trivyignore.yaml` — all previously suppressed
  CVEs are now fixed upstream
- Rewrite `SECURITY.md` with current CVE status tables

## [0.0.2] - 2025-03-25

### Added

- Initial release

[Unreleased]: https://github.com/1121citrus/pfsense-backup/compare/v1.0.16...HEAD
[1.0.16]: https://github.com/1121citrus/pfsense-backup/compare/v1.0.15...v1.0.16
[1.0.15]: https://github.com/1121citrus/pfsense-backup/compare/v1.0.14...v1.0.15
[1.0.14]: https://github.com/1121citrus/pfsense-backup/compare/v1.0.13...v1.0.14
[1.0.13]: https://github.com/1121citrus/pfsense-backup/compare/v1.0.12...v1.0.13
[1.0.12]: https://github.com/1121citrus/pfsense-backup/compare/v1.0.11...v1.0.12
[1.0.11]: https://github.com/1121citrus/pfsense-backup/compare/v1.0.10...v1.0.11
[1.0.10]: https://github.com/1121citrus/pfsense-backup/compare/v1.0.9...v1.0.10
[1.0.9]: https://github.com/1121citrus/pfsense-backup/compare/v1.0.8...v1.0.9
[1.0.8]: https://github.com/1121citrus/pfsense-backup/compare/v1.0.7...v1.0.8
[1.0.7]: https://github.com/1121citrus/pfsense-backup/compare/v1.0.6...v1.0.7
[1.0.6]: https://github.com/1121citrus/pfsense-backup/compare/v1.0.5...v1.0.6
[1.0.5]: https://github.com/1121citrus/pfsense-backup/compare/v1.0.4...v1.0.5
[1.0.4]: https://github.com/1121citrus/pfsense-backup/compare/v1.0.3...v1.0.4
[1.0.3]: https://github.com/1121citrus/pfsense-backup/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/1121citrus/pfsense-backup/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/1121citrus/pfsense-backup/compare/v0.0.2...v1.0.1
[0.0.2]: https://github.com/1121citrus/pfsense-backup/releases/tag/v0.0.2
