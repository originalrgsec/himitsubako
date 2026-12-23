# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Security

- **7-day dependency quarantine enforced by uv.** `[tool.uv] exclude-newer =
  "7 days"` keeps any release younger than 7 days out of `uv.lock`. The
  re-lock moved two docs-only packages back to releases that satisfy it:
  docutils 0.23.2 → 0.23.1 (which still carries both CVE fixes) and
  pymdown-extensions 14.0.1 → 14.0.
- **pyasn1 floor raised to 0.6.5.** The quarantine that held it at 0.6.4 has
  passed. The lock already resolved to 0.6.5.

### Changed

- Every workflow installs with `uv sync --locked`, so a lockfile that does
  not match `pyproject.toml` fails the job instead of being re-resolved.
- Workflows pin uv 0.13.6. They previously installed the newest uv release
  on every run. Every job now has a timeout.
- Dropped the expired `build!=1.4.3` exclusion from the `publish` extra.

## [0.9.3] - 2026-11-02

Release-pipeline fix. Supersedes 0.9.2, which was tagged but never
published. Carries every 0.9.1 and 0.9.2 change.

### Fixed

- **PyPI publish: Metadata-Version 2.5.** `pypa/gh-action-pypi-publish`
  v1.13.0 runs its own bundled twine 6.1.0 and rejected the wheel.
  Bumped to v1.14.3 (bundles twine 7.0.0) in `release.yml` and
  `testpypi.yml`.

## [0.9.2] - 2026-11-02

Release-pipeline fix. Supersedes 0.9.1, which was tagged but never
published: the release workflow's `twine check` step rejected the wheel.
0.9.2 carries every 0.9.1 dependency fix listed below.

### Fixed

- **Release build: Metadata-Version 2.5.** The unpinned `hatchling` build
  backend (1.32.4 and later) now emits Metadata-Version 2.5, which twine
  6.2.0 rejects as invalid. The `publish` group now uses twine `>=7.0,<8.0`
  (7.0.0, 2026-07-27, Apache-2.0), with packaging 26.0 → 26.3 as a
  transitive bump. Verified locally: `uv build` + `twine check` pass.

## [0.9.1] - 2026-11-02

Security patch release. Dependency-only; no source or public API changes.

### Security

- **Dependency CVE remediation (2026-11-02 audit).** pip-audit over the
  full lock (all extras and groups) reported 24 advisories across 11
  packages. Direct-dependency floors raised and transitive floors added
  to `[tool.uv] constraint-dependencies` so future re-locks cannot regress.
  All resolved versions cleared the 7-day supply-chain quarantine.
  - cryptography 46.0.7 → 50.0.2 (PYSEC-2026-3552/3553/3554, GHSA-537c-gmf6-5ccf)
  - urllib3 2.7.0 → 2.8.0 (PYSEC-2026-4175/4176/4177)
  - oauthlib 3.3.1 → 4.0.0 (PYSEC-2026-4114, GHSA-3jp2-3mrg-2vxc)
  - pyasn1 0.6.3 → 0.6.4 (PYSEC-2026-3455/3456/3457)
  - pydantic-settings 2.13.1 → 2.16.1 (GHSA-4xgf-cpjx-pc3j); `pydantic-settings` extra floor now `>=2.14.2`
  - certifi 2026.2.25 → 2026.10.23 (PYSEC-2026-4320)
  - idna 3.11 → 3.20 (PYSEC-2026-215)
  - pytest 9.0.2 → 9.1.1 (PYSEC-2026-1845; dev only)
  - mkdocs-material 9.7.6 → 9.8.0 (PYSEC-2026-3864; docs only)
  - pymdown-extensions 10.21.2 → 12.3 (PYSEC-2026-2999/3609/3654; docs only)

### Deferred

- **pyasn1 0.6.5** (GHSA-2qm8-x737-gmw5, GHSA-fm9c-5rcf-2q5p,
  GHSA-mm57-4v3p-rchx, GHSA-9m75-vc3g-4x39). Published 2026-10-27, so
  it is inside the 7-day quarantine until 2026-11-03. pyasn1 is
  transitive via `google-auth` (`[google]` extra only). Raise the
  constraint floor to `>=0.6.5` in the next patch.

## [0.9.0] - 2026-04-18

Sprint 9 — Sprint 8 Carry-out + Pyright Gate. Five stories totalling
7 points. Completes the Sprint 8 spawned backlog (HMB-S039/S040/S041),
installs the pyright basic-mode quality gate per DRN-077 (HMB-S037),
and codifies the scrub-skills workflow at the vault-policy level
(HMB-S038) so OWB Sprint 31+ inherits the sequencing contract.

### Added

- **`hmb rotate-key --rule <path_regex>`.** When `.sops.yaml` has
  more than one `creation_rule` with an `age` recipient, `--rule`
  selects which one to rotate. Value is a regular expression matched
  against each rule's `path_regex`; must resolve to exactly one rule
  or the command aborts non-zero with the list of matches.
  Single-rule setups are unaffected. Established by HMB-S040.
- **Pyright basic-mode gate.** `pyright>=1.1,<2.0` in `[dev]` extra;
  `pyrightconfig.json` scoped to `src/` (matches mypy); CI step
  added after `mypy` in `.github/workflows/ci.yml`. Error budget is
  zero; the three src/ issues surfaced by the HMB-S036 spike are
  suppressed inline with scoped `# pyright: ignore[<rule>]`
  directives naming each rule. Established by HMB-S037.
- **`.pre-commit-config.yaml`** with opt-in local hooks (ruff check,
  ruff format, mypy, pyright) running through the project venv via
  `uv run` so local and CI cannot drift. Opt in with
  `uv run pre-commit install`. Part of HMB-S037.

### Changed

- **`hmb init` exits non-zero on sops encrypt failure.** Previously
  warned and continued, leaving a misleading plaintext
  `.secrets.enc.yaml` on disk; now unlinks the plaintext file and
  raises a `ClickException`. **Behavior change for consumer
  scripts** that relied on the warn-and-continue path — the minor
  version bump covers the semver break for pre-1.0 releases.
  Established by HMB-S039.
- **`hmb rotate-key` no longer silently collapses multi-rule
  `.sops.yaml`.** Previously overwrote every `creation_rules[].age`
  field with the new public key, destroying multi-recipient
  configurations without warning. Now aborts non-zero on ambiguity
  (with a list of each rule's `path_regex` and current `age`) and
  requires `--rule` to select one rule. Established by HMB-S040.
- **`BackendRouter.list_keys` partial-failure notice** is now emitted
  via `warnings.warn(UserWarning)` instead of direct
  `print(..., file=sys.stderr)`. Library consumers can suppress or
  capture through standard `warnings` machinery. Part of HMB-S041
  (LOW-4).
- **CONTRIBUTING.md** lists pyright alongside ruff/mypy/pytest in
  the quality-gate section; documents the pre-commit opt-in. Part of
  HMB-S037.

### Security

- **Atomic age keys file creation.** `_ensure_age_key()` now creates
  the age private-key file via
  `os.open(O_CREAT|O_WRONLY|O_EXCL, 0o600)` + `os.write`. Previously
  `write_text()` respected the process umask (typically 0o644 or
  0o664) and a trailing `chmod(0o600)` narrowed the mode, leaving a
  race window during which the age private key was world-readable on
  a shared multi-user host. Closes HMB-S034 HIGH-3 carry-out.
  Established by HMB-S039.
- **Audit directory mode warning.** `_ensure_audit_dir` now emits a
  one-time `UserWarning` if the audit directory pre-exists with a
  mode wider than 0o700. The mode is not narrowed — the
  "do not chmod down on every write" invariant is preserved. Part
  of HMB-S041 (SEC-LOW-3).
- **BitwardenBackend session invalidation.** `_raise_friendly` now
  clears `self._session` when `bw` reports a locked vault, so the
  next operation re-runs `unlock_command` instead of retrying with a
  dead session token. Part of HMB-S041 (SEC-LOW-2).
- **`User-Agent: himitsubako/<version>` on OAuth device-flow POSTs.**
  Improves Google-side telemetry distinguishability for incident
  response. Part of HMB-S041 (SEC-LOW-4).

### Fixed

- **`_default_post` direct test coverage.** Previously only tested
  indirectly via the flow-level tests that injected a fake
  transport. New tests exercise the HTTPError-with-JSON-body path
  (returns dict, not raises), the URLError wrap (BackendError with
  endpoint named, no urllib traceback leaked), and the User-Agent
  header. Part of HMB-S041 (LOW-3).
- **`HimitsubakoSettingsSource` cache lifetime documented.**
  `_resolve_backend` caches the backend on `self._backend` for the
  source's lifetime; if on-disk config changes mid-process, callers
  must construct a new source. Documented in the method docstring.
  Part of HMB-S041 (MED-6).

### Policy / governance (vault-only, not in this repo)

- **Scrub-skills section in `Obsidian/code/development-process.md`.**
  Names `/simplify`, `/code-review`, and `/refactor-clean` as
  concrete steps in the SDLC, with strict ordering, per-skill
  blocking rules, and a sprint-close record-keeping requirement.
  Quick reference at
  `Obsidian/code/scrub-skills-quick-reference.md`. OWB Sprint 31
  inherits via OWB-S140 (absorb story filed). Established by
  HMB-S038.

## [0.8.0] - 2026-04-18

Sprint 8 — Code Quality Scrub. Four-pass scrub toolchain run as the
reference implementation for OWB Sprint 31 to reuse:
`/simplify` → `/code-review` → `/refactor-clean` → pyright triage spike.
Eight points across four stories. Net effect: tighter code, hardened
subprocess + redaction surface, one public API removal, and pyright
basic-mode adoption per DRN-073.

### Added

- **`docs/public-api-changes.md`.** Canonical record of public-API
  changes between releases. Downstream consumers (open-workspace-builder,
  home-ops, and internal consumers) read this file to absorb breaking
  changes in their next sprint. Format: removed / renamed / signature-
  changed sections, per release. Established by HMB-S035.
- **`pyrightconfig.json`** at repo root. Basic mode per
  [DRN-073](https://github.com/originalrgsec/...) and DRN-077;
  `venvPath`/`venv` keys configured so pyright resolves project
  dependencies from `.venv`. Three `reportUnknown*` rules suppressed to
  prevent third-party stub gaps from drowning real signal. CI integration
  is deferred to HMB-S037 (Sprint 9). Established by HMB-S036.
- **`docs/pyright-basic-inventory.json`** and
  **`docs/pyright-strict-inventory.json`.** Snapshot inventories from
  the HMB-S036 spike — basic 25 errors, strict 1161 errors. Used to
  size follow-up annotation work in Sprint 9-10.
- **Redaction patterns for Google OAuth refresh tokens (`1//<...>`)
  and age private keys (`AGE-SECRET-KEY-1<...>`).** `_redaction.py`
  now runs three patterns in sequence; previously only matched generic
  base64-shaped opaque tokens (40+ chars). Per HMB-S034 finding
  SEC-MED-2.

### Changed

- **`bitwarden.unlock_command` is now parsed with `shlex.split()` and
  executed with `shell=False`.** Shell metacharacters in the config value
  no longer trigger command execution; `pass show <path>`-shape commands
  continue to work; pipelines need a wrapper script. Closes the command
  injection vector documented as T-022 residual risk. Per HMB-S034
  finding SEC-HIGH-3 / HIGH-2.
- **`hmb rotate-key` writes `.sops.yaml` atomically** via tempfile +
  `os.replace`. A SIGKILL or disk-full mid-write previously left the
  config truncated; now leaves either the old or new content, never
  partial. Per HMB-S034 finding HIGH-1.
- **`hmb rotate-key` and `hmb init` honor `HIMITSUBAKO_SOPS_BIN`** when
  invoking `sops`. Previously hardcoded the bare `"sops"` PATH name,
  bypassing the binary-resolution mitigation already in place for
  `SopsBackend`. Per HMB-S034 finding SEC-HIGH-2.
- **30s subprocess timeouts** added to `hmb rotate-key` (`sops
  updatekeys`), `hmb init` (`age-keygen`, `sops --encrypt`). Previously
  no timeout; a hung subprocess could block the CLI indefinitely. Per
  HMB-S034 finding MED-3.
- **SOPS stderr is redacted** before being interpolated into
  `BackendError.detail`. Previously the raw subprocess stderr passed
  through to callers and the audit log. Per HMB-S034 finding SEC-HIGH-1
  (decrypt + encrypt) and SEC-MED-4 (`sops updatekeys`).
- **Google OAuth `error_description` is redacted** before being included
  in error messages. Google's `error_description` for some codes can
  echo back submitted credentials. Per HMB-S034 finding MED-1.
- **`_default_post` no longer embeds payload bytes** in
  `BackendError.detail` on non-JSON OAuth response. Previously included
  `payload[:200]!r` which could leak server-echoed request bytes
  (including `client_secret`). Now reports byte count only. Per HMB-S034
  findings SEC-MED-1 / MED-2.
- **`hmb rotate-key --new-key`** now uses
  `click.Path(exists=True, dir_okay=False, path_type=Path)` so click
  handles the existence check at parse time. Exit code for a missing
  file changes from 1 (ClickException) to 2 (click parse error). Per
  HMB-S034 finding LOW-5.
- **`_read_rotation_value` now strips `\r\n`, not just `\n`.** A
  Windows-encoded credential file would have silently included a
  trailing carriage return in the stored secret. Per HMB-S034 finding
  LOW-1 / SEC-LOW-1.

### Fixed

- **Explicit `import urllib.error`** in `google_oauth_rotate.py`.
  Previously relied on `urllib.request` indirectly importing
  `urllib.error`; worked at runtime but a urllib internals change could
  have broken it silently. Surfaced by HMB-S036 pyright spike.
- **`set_secret` narrowing.** `value: str | None` after the
  google-oauth / value-from-prompt branches is non-None at runtime; an
  `assert` makes that visible to type checkers. Surfaced by HMB-S036
  pyright spike.
- **`generate_envrc()` and `_managed_block()` no longer duplicate the
  sops eval line.** `generate_envrc()` now delegates to
  `_managed_block()` instead of inlining the same construction. Output
  byte-identical. Per HMB-S033 finding Q6.
- **`_rotate_google_oauth(backend_name=)` parameter removed.** The
  parameter was always `target.backend_name` at the caller; now derived
  inside the function. Per HMB-S033 finding Q3.

### Removed

- **`himitsubako.backends.google_oauth.GoogleOAuthBackend.credential_name`
  property** — removed without deprecation. Speculative API added in
  HMB-S030 with no callers in any internal repo. Documented in
  `docs/public-api-changes.md`. Per HMB-S035 finding B1.
- **`himitsubako.cli.init._build_envrc`** — internal forwarder for
  v0.1.0 tests that no longer exist. Single internal caller now uses
  `direnv.generate_envrc` directly. Per HMB-S035 finding A1.
- **`HimitsubakoSettingsSource.prepare_field_value`** — internal no-op
  override that matched the `pydantic_settings.PydanticBaseSettingsSource`
  base-class default for non-complex fields (we hardcode
  `value_is_complex=False`). Per HMB-S035 finding A3.

### Test infrastructure

- New `tests/test_redaction.py` — 14 tests covering generic, Google
  refresh token, and age private key patterns + combined-input cases.
- 3 new tests in `tests/test_bitwarden_backend.py` — shell-injection
  regressions for the `unlock_command` switch from `shell=True` to
  `shlex.split() + shell=False`.
- 3 new tests in `tests/test_cli_rotate.py` — `HIMITSUBAKO_SOPS_BIN`
  honored, `.sops.yaml` atomic rollback on simulated disk-full,
  `\r\n` strip from a Windows-encoded credential file.
- `test_concurrent_writes_are_atomic` (audit log) switched from
  `multiprocessing.get_context("fork")` to `spawn`. fork is unsafe in
  multithreaded processes and Python 3.12+ deprecates the macOS default.
  Worker callable moved to module scope to be picklable. Per HMB-S034
  finding MED-5.

### Stories

| Story | Title | Pts | PR |
|---|---|---|---|
| HMB-S033 | `/simplify` skill scrub | 2 | #2 |
| HMB-S034 | `/code-review` skill scrub | 2 | #3 |
| HMB-S035 | `/refactor-clean` scrub + public-API changelog | 2 | #4 |
| HMB-S036 | Pyright strict triage spike + DRN-077 | 2 | #5 |

### Spawned backlog

Per HMB-S034 finding triage, three follow-up stories filed:

- **HMB-S039** — Fix age private-key file mode race in `hmb init` (HIGH-3, ~1pt).
- **HMB-S040** — `hmb rotate-key` multi-rule `.sops.yaml` safety (MED-4, ~1pt).
- **HMB-S041** — Code-review tech-debt bundle (MED-6, LOW-2/3/4, SEC-LOW-2/3/4, ~2pt).

HMB-S037 (pyright pre-commit hook install) sized at 1pt based on HMB-S036
spike data.

### Test count

- Sprint baseline: 254 (v0.7.0)
- Sprint close: 274 (+20)
- Coverage: 85.84% → 85.83% (no meaningful change)

### Decisions

- **DRN-077** — himitsubako adopts pyright in basic mode per DRN-073.

## [0.7.0] - 2026-04-14

Sprint 7 exits maintenance mode with Google OAuth support and a P1 SOPS
bug fix. Three stories, eight points. New `google-oauth` composite
backend type, `hmb rotate` plugin for OAuth refresh tokens with device
flow and browser flow, and SOPS subprocess env propagation for non-default
key paths.

### Added

- **Google OAuth credential backend (HMB-S030).** New `google-oauth`
  credential type in `.himitsubako.yaml` groups the three Google OAuth
  secrets (client_id, client_secret, refresh_token) as one logical
  credential. Delegates storage to any existing backend (`sops`, `env`,
  `keychain`, `bitwarden-cli`). Python API exposes
  `himitsubako.get_google_credentials(key)` which returns a live
  `google.oauth2.credentials.Credentials` object ready for
  `google-api-python-client` consumers. CLI: `hmb get <cred>` emits JSON
  with all three fields, `hmb set <cred>` prompts for each field
  separately. Individual constituent keys remain accessible via the
  normal `hmb get <key>` / Python `get(key)` paths. Optional
  dependencies `google-auth>=2.49.0,<3.0,!=2.49.2` and
  `google-auth-oauthlib>=1.3.1,<2.0` under the new `[google]` extras.
- **`hmb rotate` Google OAuth plugin (HMB-S032).** When the resolved
  target is a google-oauth credential, `hmb rotate` runs an OAuth
  authorization flow to obtain a fresh refresh token and writes it back
  to the configured storage backend automatically. Two modes: device
  flow (default) prints a verification URL and user code that works over
  SSH, in containers, and any environment without a browser; `--browser`
  flag uses `InstalledAppFlow` with a localhost callback for desktop use.
  New audit log `method` field records which flow was used. Device flow
  errors include a remediation hint pointing at `--browser` when the
  GCP OAuth client is not configured for device flow.

### Fixed

- **SopsBackend now propagates `age_identity` and `config_file`
  (HMB-S031).** `.himitsubako.yaml`'s `sops.age_identity` is now passed
  to the sops subprocess as `SOPS_AGE_KEY_FILE` env var, and a new
  `sops.config_file` option is passed as `--config`. Without this,
  consumers with non-default key paths or `.sops.yaml` locations hit
  "identity did not match any of the recipients" errors even with a
  correctly populated config. The `age_identity` field is now `str | None`
  with a default of `None` (SOPS uses its own default resolution). Tilde
  expansion applied uniformly to `secrets_file`, `age_identity`, and
  `config_file`. Unblocks home-ops HOP-S106 secrets migration.

### Changed

- **`write_audit_entry` gains an optional `method` field.** JSONL schema
  evolution is backward-compatible; legacy entries omit the field. Used
  today by `hmb rotate` to record `method: device` or `method: browser`
  on google-oauth rotations.

## [0.6.0] - 2026-04-11

Sprint 6 clears the remaining backlog with docs polish and a CI safety
net. Three stories, five points, no library code changes. The backlog
is empty after this sprint; the project enters maintenance mode.

### Added

- **TestPyPI dry-run workflow (HMB-S027).** New
  `.github/workflows/testpypi.yml` triggered on pre-release tags
  (`v*-rc*`). Mirrors the production release workflow but publishes to
  TestPyPI, giving every release a low-risk rehearsal before the real
  PyPI publish. Same SHA-pinned actions, Trusted Publishers OIDC, PEP
  740 attestations, and required-reviewer gate. Tag patterns are
  mutually exclusive with `release.yml`. Motivated by the v0.3.0 →
  v0.3.1 incident where a Docker image pull failure was only caught on
  the production tag.

### Changed

- **Attestation docs use version placeholders (HMB-S028).** All
  hardcoded `v0.4.0` references in `docs/security/attestations.md`
  verification commands replaced with `<VERSION>` placeholders. An
  admonition callout explains the substitution convention and the `v`
  prefix difference between git refs and pip arguments.
- **Docs site aligned with OWB brand identity (HMB-S029).** Palette
  switched from stock indigo to the originalrgsec gold (#D4A017) /
  royal blue (#3A5BA0) scheme with dark-first slate mode. System
  sans-serif font stack (`font: false`), profile-avatar logo and
  favicon, gold glow effects on navigation, and custom admonition
  styling. Brand CSS ported from open-workspace-builder; layout classes
  (hero, feature cards, buttons) excluded.

## [0.5.0] - 2026-04-11

Sprint 5 expands distribution reach beyond PyPI and closes the macOS CI gap.
Three stories, seven points, no library code changes.

### Added

- **macOS runner for keychain integration tests (HMB-S024).** The CI
  workflow now includes a `test-macos` job on `macos-latest` (arm64) that
  exercises the keychain backend against a real macOS login Keychain.
  Uses SHA256-verified sops + age darwin-arm64 binaries, single Python
  3.13 to control 10x macOS runner cost, and a runtime arch assertion
  to fail clearly if the runner image shifts to x86_64. All `uses:`
  directives are SHA-pinned per supply-chain policy.
- **conda-forge recipe (HMB-S025).** A `recipe.yaml` (v1 format, CEP 13)
  for conda-forge was written and submitted as
  [conda-forge/staged-recipes#32938](https://github.com/conda-forge/staged-recipes/pull/32938).
  Uses PyPI sdist as source, `noarch: python`, and lists all five
  runtime dependencies. Merge is controlled by conda-forge maintainers.
  Local copy at `conda/recipe.yaml`.
- **Homebrew tap (HMB-S026).** A new repo
  [originalrgsec/homebrew-tap](https://github.com/originalrgsec/homebrew-tap)
  provides `brew install originalrgsec/tap/himitsubako`. The formula
  passes `brew audit --new` and `brew test` clean. Includes all
  transitive Python dependencies as resource stanzas, depends on Rust
  for building pydantic-core from sdist, and recommends `sops` + `age`.

## [0.4.0] - 2026-04-11

Sprint 4 closes the loops still open after the v0.3.1 PyPI publish:
a credential rotation command with an append-only audit trail, a live
published docs site at [originalrgsec.github.io/himitsubako](https://originalrgsec.github.io/himitsubako/),
and PEP 740 / Sigstore provenance attestations on every release artifact.
Three stories, seven points, no new runtime dependencies.

### Added

- **`hmb rotate <credential>` — credential value rotation with audit log
  (HMB-S021).** A new CLI command that rotates a single credential's
  value through `BackendRouter` and appends a JSON Lines entry to
  `~/.himitsubako/audit.log`. Distinct from `hmb rotate-key`, which
  rotates the age master key; the help text of both commands calls out
  the distinction in the first line. Reads the new value from stdin
  (pipe) or `--value-from-file`, and refuses a `--value` argv flag
  entirely — secrets on the command line are not supported by design.
  The audit log is created with mode 0600 inside a 0700 parent
  directory, uses `O_APPEND` atomic single-writes so concurrent
  rotations from separate processes interleave cleanly, and passes
  every `error` field through the shared token redaction helper
  (`_redaction.redact_tokens`, lifted out of the Bitwarden backend in
  the same commit) before writing to disk. On success the command
  prints `rotated <credential>`; on audit-write failure after a
  successful rotation it emits a stderr warning and still exits 0,
  because rolling back a successful rotation to preserve a log line
  is the wrong trade-off.
- **Live documentation site (HMB-S022).** The mkdocs-material site
  built in v0.3.0 is now deployed to
  [originalrgsec.github.io/himitsubako](https://originalrgsec.github.io/himitsubako/)
  on every push to `main` via a new SHA-pinned workflow at
  `.github/workflows/docs.yml`. Docs track the tip of `main`, not the
  last release tag, so doc-only fixes reach users without waiting for
  the next version bump. The `Documentation` URL in `pyproject.toml`
  `[project.urls]` has been flipped from the GitHub README anchor to
  the live Pages URL, so PyPI metadata for v0.4.0 links users to the
  real site. README carries a new `docs` badge alongside the existing
  `ci` and `PyPI` ones.
- **PEP 740 / Sigstore provenance attestations on every PyPI release
  (HMB-S023).** `attestations: true` is now set on the
  `pypa/gh-action-pypi-publish` step in `release.yml`, and the publish
  job carries an additional `attestations: write` permission scoped
  to itself. Every wheel and sdist on
  [pypi.org/project/himitsubako/](https://pypi.org/project/himitsubako/)
  from v0.4.0 onward ships with an attached Sigstore attestation
  bundle bound to the exact GitHub Actions release run that produced
  it. Downstream users can verify a release with either
  `gh attestation verify` or `python -m sigstore verify identity`;
  the full guide lives in the docs at
  [`security/attestations.md`](https://originalrgsec.github.io/himitsubako/security/attestations/).
  The threat model adds T-034 (attestation binding misconfiguration),
  T-038 (downstream non-verification), and mitigations M-027 and M-031.

### Changed

- **`src/himitsubako/backends/bitwarden.py` imports `redact_tokens`
  from `src/himitsubako/_redaction.py`.** The 40+-char base64 regex
  that redacts BW_SESSION tokens from Bitwarden `bw` stderr (HMB-S009
  review) has been lifted into a shared helper module so the audit
  log can reuse it without creating a dependency cycle. Behavior is
  unchanged; regression-guarded by the existing Bitwarden redaction
  tests.

### Security

- **T-034, T-035, T-036, T-037, T-038 added to the threat model.**
  v0.4.0 introduces three new attack surfaces (`hmb rotate` audit log,
  GitHub Pages deployment, Sigstore attestations) and each is reviewed
  in a new "v0.4.0 Release Polish Surface Review" section of
  `threat-model.md`. Highest residual risks are T-038 (downstream
  non-verification, accepted with documentation mitigation) and T-036
  (audit log tampering, accepted as a local log whose threat model is
  "evidence for me, not against me"). T-035 is mitigated to Low by
  job-scoped deploy permissions.

### Operator actions required before tagging v0.4.0

1. **GitHub Pages enablement.** Flip Settings → Pages → Source to
   "GitHub Actions" on `github.com/originalrgsec/himitsubako`. The
   workflow cannot enable this itself; without the flip, the first
   `docs.yml` run will fail at `actions/deploy-pages` with a missing
   Pages site error. **Completed 2026-04-11** before the sprint-close
   merge.
2. **TestPyPI dry run — skipped by operator decision.** The Sprint 4
   plan called for a pre-release tag (`v0.4.0-rc.1`) against TestPyPI
   before the real `v0.4.0` tag. This step was skipped during
   sprint close for three reasons: (a) the current `release.yml`
   trigger regex excludes pre-release tags, so exercising it would
   require a separate TestPyPI workflow and a second Trusted
   Publisher binding; (b) the attestation change is a single line on
   an already-tested workflow, not a new release surface; (c) the
   `pypi-release` environment's required-reviewer gate is the real
   safety net — a failed attestation publish would pause for human
   approval rather than silently ship bad artifacts. A dedicated
   TestPyPI dry-run workflow may be added as HMB-S027 in a future
   sprint if the need arises; for v0.4.0 the risk is accepted.

### Test count and coverage

- Tests: 190 → 210 (+20 covering `audit.py` and `rotate_credential`)
- Coverage: 85.80% → 86.13%
- All four quality gates green on every commit: `ruff check`,
  `ruff format --check`, `mypy`, `pytest`.

## [0.3.1] - 2026-04-11

First public PyPI release. The v0.3.0 tag exists in git history but
was never published to PyPI: the release workflow's `publish` step
failed at `docker pull` because `pypa/gh-action-pypi-publish` is a
Docker container action whose registry image is tagged by release
version, not by commit SHA. The action wrapper attempted to pull
`ghcr.io/pypa/gh-action-pypi-publish:<commit-sha>` and the registry
returned `manifest unknown` because no such tag exists. Nothing
reached pypi.org during the failed run.

### Fixed

- **Release workflow — `pypa/gh-action-pypi-publish` switched from
  SHA-pin to version tag (`@v1.13.0`).** Documented as the only
  Docker-container-action exception to the project's SHA-pinning
  policy. PyPA does not move version tags, the action is published
  by the official Python Packaging Authority (also the operator of
  pypi.org), and v1.13.0 is well past the 7-day quarantine window —
  the trust delta vs SHA pinning is small in practice. The header
  comment in `.github/workflows/release.yml` documents the
  exception in full so future maintainers do not "fix" it back.

No library code changes between v0.3.0 and v0.3.1; the entire diff is
the one-line action pin in the release workflow plus this CHANGELOG
entry. Everything in the [0.3.0] section below also applies to v0.3.1.

## [0.3.0] - 2026-04-11

Sprint 3 closes himitsubako's path to PyPI. Seven stories land together:
the CRUD closeout (`hmb delete`, `hmb status`), a real integration test
suite that surfaced and fixed a latent SOPS encryption bug that had
broken every `hmb set` since v0.1.0, a CI pipeline with SHA-pinned
actions and verified `sops`+`age` binaries, a full mkdocs-material
documentation site, local-only integration tests for keychain / bw /
direnv, and the release workflow + Trusted Publishers OIDC binding
that publishes to PyPI on every `v*.*.*` tag.

### Added — CLI commands

- **HMB-S018 — `hmb delete` CLI command.** Removes a secret from the
  configured backend with a confirmation prompt (`--force` / `--yes`
  to skip, `--missing-ok` for idempotent cleanup). Routed dispatch
  names the resolved target backend in the prompt rather than the
  router wrapper. Exit codes: `0` success, `1` not found, `2` backend
  error (env backend read-only, keychain denied, etc.).

- **HMB-S019 — `hmb status` diagnostic command.** Read-only
  introspection of the active configuration: config path, default
  backend, SOPS binary + age recipients from `.sops.yaml`, the
  `BackendRouter` table in declaration order, and a per-backend
  ping-style availability check. `--json` emits a single JSON object
  for scripting. Never reads, writes, or enumerates any credential.
  Also adds a public `KeychainBackend.check_availability()` method.

### Added — testing and infrastructure

- **HMB-S013 — CI-runnable integration test suite.** New
  `tests/integration/` tree with 26 real-binary tests for SOPS and env
  backends, `BackendRouter` dispatch, and the full
  `hmb init → set → get → list → delete → status` CLI flow. Excluded
  from the default `uv run pytest` via `--ignore=tests/integration`;
  run explicitly with `uv run pytest tests/integration/`.

- **HMB-S014 — GitHub Actions CI pipeline.**
  `.github/workflows/ci.yml` runs ruff check, ruff format check, mypy,
  unit tests with a `--cov-fail-under=80` gate, and the S013
  integration subset on every push to `main` and every PR. Matrix:
  Python 3.12 and 3.13 on `ubuntu-latest`. Every `uses:` reference is
  SHA-pinned; `sops` v3.12.2 and `age` v1.3.1 are installed from
  upstream releases with SHA256 verification. Top-level
  `permissions: contents: read`, concurrency group cancels stale
  runs, no repo secrets consumed.

- **HMB-S020 — local-only integration tests.** New test modules for
  the backends that cannot run in default CI: `test_keychain_real.py`
  (macOS login keychain with UUID-prefixed service and finalizer
  teardown), `test_bitwarden_real.py` (gated on an explicit
  `HMB_TEST_BW_SESSION` env var with per-test folder isolation), and
  `test_direnv_real.py` (real `direnv allow`/`exec`/`deny` isolation,
  covering duplicate-marker refusal and shlex-quoted tricky filenames
  end-to-end). 14 new tests total.

### Added — release infrastructure

- **HMB-S016 — PyPI publish preparation.** `pyproject.toml` version
  bumped to `0.3.0`; `src/himitsubako/__init__.py` `__version__`
  matches. `project.urls` now declares Documentation and Changelog
  URLs. New `CONTRIBUTING.md` (development setup, running unit vs
  integration tests, dependency license discipline, release
  checklist) and `SECURITY.md` (supported versions, private
  vulnerability reporting via GitHub Security Advisories, in-scope
  and out-of-scope boundaries, regression-guarded defense list). New
  `.github/workflows/release.yml` triggered on final `v*.*.*` tags:
  verify → build → publish jobs. Publish uses Trusted Publishers
  OIDC (`pypa/gh-action-pypi-publish@v1.13.0`, SHA-pinned) bound to
  the `pypi-release` GitHub Actions environment with a required-
  reviewer approval gate. No long-lived PyPI API tokens. A build-job
  guard asserts that the git tag, `pyproject.toml` version, and
  `himitsubako.__version__` all agree before any artifact is
  produced. Local smoke test before this commit: wheel and sdist
  built via `python -m build`, `twine check dist/*` PASSED, scratch
  venv install of the wheel reports `hmb, version 0.3.0`.

### Docs

- **HMB-S015 — mkdocs-material documentation site.** New `docs/` tree
  plus top-level `mkdocs.yml` configuring the `material` theme with a
  light/dark palette toggle and tabbed navigation. Pages: landing,
  getting-started walkthrough, full CLI reference, configuration and
  `BackendRouter` guide, one backend page each for SOPS / env /
  keychain / bitwarden-cli, integration pages for pydantic-settings
  and direnv, a user-facing security summary, a "why not ..." section,
  and a changelog page that renders `CHANGELOG.md` via the snippets
  extension. `uv run mkdocs build --strict` is green in 0.3 s. Deploy
  target intentionally deferred — the build is the success criterion;
  GitHub Pages / Read the Docs / Cloudflare Pages selection is a
  follow-up decision.

### Fixed

- **HMB-S013 (discovered by new integration tests) —
  `SopsBackend._encrypt` could not encrypt against a default-init'd
  vault.** The backend writes to a `tempfile.mkstemp(suffix=".yaml")`
  tempfile and then calls `sops --encrypt --in-place <tmpfile>`.
  sops applies `.sops.yaml`'s `creation_rules` `path_regex` against
  the file it's operating on — which is the tempfile name, not
  `.secrets.enc.yaml` — so sops aborts with `error loading config:
  no matching creation rules found`. This broke every `hmb set` /
  `hmb delete` / rotate path in v0.1.0 through v0.2.0; unit tests
  did not catch it because subprocess was mocked. The fix passes
  `--filename-override <real_secrets_file>` so sops applies the
  creation_rules against the real target path. Requires
  **sops >= 3.8.0** (the version that introduced `--filename-override`);
  the README and backend table now document the minimum. A unit
  regression test in `TestSopsBackendFilenameOverride` pins argv
  ordering so the flag cannot silently drop.

### Chore

- Codebase-wide `ruff format` pass so the CI format-check stays green.
- mypy strict pass over `src/`; one pre-existing type narrowing in
  `cli/secrets.py::list_secrets` annotated as `SecretBackend | None`.
- Register `bitwarden` and `direnv` pytest markers to support the
  S020 opt-in local-only suites and the S014 CI filter.

## [0.2.0] - 2026-04-11

Sprint 2 ships the alternate-backend track and the per-credential
routing dispatcher that ties them together. v0.2.0 turns himitsubako
from "a SOPS wrapper" into "a multi-backend credential abstraction"
without breaking any v0.1.x configuration.

### Added — backends

- **HMB-S007 — first-class environment variable backend.** `EnvBackend(prefix: str = "")`
  in `himitsubako.backends.env`. Read-only by design (`set`/`delete`
  raise `BackendError`). With a configured prefix, `get("DB_PASSWORD")`
  resolves `MYAPP_DB_PASSWORD` and `list_keys()` returns matching
  variables with the prefix stripped. The internal `_EnvFallbackBackend`
  shim is removed; no-config fallback now returns the real `EnvBackend()`.
  `hmb list` against an unprefixed env backend emits a stderr warning
  so users do not mistake inherited shell credentials for app secrets.

- **HMB-S008 — macOS Keychain backend.** `KeychainBackend(service: str)`
  in `himitsubako.backends.keychain`. Wraps the `keyring` library
  (optional `[keychain]` extra). `list_keys()` raises `BackendError`
  unconditionally because the keyring API does not expose enumeration —
  the CLI catches this and prints a friendly "this backend does not
  support listing" message. Insecure-backend deny-list at first call:
  the resolved `keyring.get_keyring()` is rejected if its **MRO** matches
  `Null`, `PlaintextKeyring`, `EncryptedKeyring`, or `fail.Keyring`,
  preventing both direct and subclass-based bypass on misconfigured
  Linux hosts.

- **HMB-S009 — Bitwarden CLI subprocess backend.** `BitwardenBackend(folder, bin, unlock_command)`
  in `himitsubako.backends.bitwarden`. Invokes the `bw` system binary;
  no `bitwarden-sdk` Python dependency (the SDK is non-OSI; see the
  COR-S037 retrospective). Three modes:
  - **Strict (default):** `BW_SESSION` must be set; the library never
    prompts. Missing/empty session raises a clear `BackendError`.
  - **Pinned bin:** `bin=` constructor arg or `HIMITSUBAKO_BW_BIN` env
    var pins an absolute path, mitigating T-005 (PATH hijack of `bw`).
  - **Shell-out unlock:** `unlock_command` runs a configured command,
    captures stdout as the master password, pipes it to `bw unlock --raw`
    via `BW_PASSWORD` env var (NOT argv) to obtain a session token used
    in-memory only. Token is never written to disk or logged.
  Hardened secrecy: `BW_SESSION` is never logged or interpolated into
  errors; the `_raise_friendly` helper redacts any base64 token-like
  string from `bw` stderr before re-raising. All subprocess calls use
  a 30s timeout matching SOPS.

### Added — dispatcher

- **HMB-S012 — `BackendRouter` per-credential routing.** New
  `himitsubako.router.BackendRouter` implements `SecretBackend` and
  dispatches each key to the configured backend. Resolution order:
  exact match in `config.credentials` → first matching glob (declaration
  order, `fnmatch.fnmatchcase`) → `default_backend`. `list_keys()`
  aggregates across all backends in use; backends that raise on
  `list_keys` (keychain) are caught, logged to stderr as a partial-
  failure warning, and skipped. Backend instances are cached on first
  construction. Both `cli/secrets.py` and `api.py` were refactored to
  return a router rather than a single backend, so all CLI commands and
  Python API calls transparently support per-credential routing.

  **Backward compatibility:** configs with no `credentials:` section
  behave identically to v0.1.x. All v0.1.x tests pass unchanged.

### Added — integrations

- **HMB-S010 — direnv helper.** New `himitsubako.direnv` module with
  `generate_envrc()` and `update_envrc()`. The managed block is
  delimited by `# --- himitsubako start ---` and `# --- himitsubako end ---`
  markers; `update_envrc` preserves any user lines outside the markers
  and replaces the managed block in place. Idempotent. Refuses to
  operate on a `.envrc` with duplicate markers (would silently corrupt
  user lines between blocks). The `secrets_file` path is `shlex.quote`d
  before interpolation into the eval line so paths with spaces or shell
  metacharacters cannot break the eval. New `hmb direnv-export` CLI
  command regenerates the managed block on demand. `hmb init` uses the
  new helper for the initial `.envrc`; `hmb set` calls `update_envrc()`
  best-effort after a successful sops write.

- **HMB-S011 — pydantic-settings source.** `HimitsubakoSettingsSource`
  in `himitsubako.pydantic` extends `PydanticBaseSettingsSource` to
  pull each settings field from a himitsubako backend or router. Use
  in `settings_customise_sources` to mix backends in a single settings
  model — `db_password` from SOPS, `oauth_client_secret` from Keychain,
  routed by `.himitsubako.yaml`. Recommended source order documented
  in the module: `init kwargs > env > himitsubako > dotenv > file_secret > defaults`.
  Optional `[pydantic-settings]` extra; ImportError converts to a clear
  BackendError naming the install command.

### Config schema additions

- `HimitsubakoConfig.credentials: dict[str, CredentialRoute]` — new
  optional section for per-credential routing.
- `BitwardenConfig.bin: str | None` and `BitwardenConfig.unlock_command: str | None`
  — for HMB-S009.
- `extra=forbid` on `CredentialRoute` rejects unknown fields.

### Security

- **T-005 mitigated** (HMB-S009): `bw` binary path can be pinned via
  `HIMITSUBAKO_BW_BIN` or config to prevent PATH hijack.
- **T-007 partially mitigated** (HMB-S009): `BW_SESSION` is never logged
  or interpolated into error strings; `bw` stderr is sanitized to redact
  base64 token-like substrings before re-raising. The OS-level
  visibility of env vars to same-user processes remains an accepted
  limitation of the env-var session model.
- **T-008 mitigated** (HMB-S009): 30-second subprocess timeout on all
  `bw` calls, matching the SOPS pattern from v0.1.1.
- **T-020 mitigated** (HMB-S008): Keychain access delegates to the OS
  via the keyring library; first access from a new binary triggers a
  Touch ID / password prompt on macOS.
- **T-022 mitigated via M-014** (HMB-S009): Documentation guidance on
  safe `unlock_command` choices; the library does not log unlock_command
  output.
- **T-023 mitigated via M-015** (HMB-S008): Insecure-backend deny-list
  at first call, with MRO-based subclass detection.

### Test state

- 80 → 156 passing tests (+76, +95%)
- Coverage 86.27% → 84% (broader surface, same density)
- ruff clean
- Code review (python-reviewer): 2 CRITICAL + 4 HIGH findings, all
  fixed before tag. Findings included BW_SESSION leak via stderr
  passthrough (now redacted), BW_PASSWORD env var defense-in-depth
  cleanup, keychain MRO bypass (now MRO-checked), direnv duplicate
  markers (now refused), direnv shlex injection (now quoted).

[0.2.0]: https://github.com/originalrgsec/himitsubako/commits/v0.2.0

## [0.1.1] - 2026-04-11

Hardening release. Closes the four known limitations flagged at v0.1.0 ship time
(threat-model items T-001, T-004, T-010, T-018; ADR open question OQ-4).
No new public surface beyond the additions listed below; v0.2.0 alternate
backends still land in the next sprint.

### Added

- `SopsBackend(secrets_file, sops_bin=None)` — new optional `sops_bin` argument
  pins the `sops` binary path instead of relying on PATH lookup.
- `HIMITSUBAKO_SOPS_BIN` environment variable — when set and non-empty, takes
  precedence over both the constructor argument and the config field.
- `sops.bin` field in `.himitsubako.yaml` — optional path to a non-PATH `sops`
  binary, plumbed through both the CLI (`hmb get/set/list/rotate-key`) and the
  Python API. Defaults to `None`, preserving v0.1.0 behavior.
- `hmb get KEY --reveal` (`-r`) — boolean flag that authorizes printing the
  decrypted value to a TTY. When stdout is a pipe or redirect, the flag is
  optional and the value is printed as before, so `$(hmb get KEY)` and
  `hmb get KEY | pbcopy` continue to work unchanged.

### Changed

- All `subprocess.run` calls in `SopsBackend` now pass `timeout=30s` (hardcoded
  module constant `_SOPS_TIMEOUT_SECONDS`). Timeouts are caught and re-raised
  as `BackendError("sops", "sops <decrypt|encrypt> timed out after 30s")`.
- `SopsBackend._encrypt` writes the temp plaintext file with mode `0o600` from
  creation (via `os.fchmod`), and re-asserts `0o600` on the destination file
  after the atomic rename. The destination mode is now independent of the
  caller's umask.
- `hmb get KEY` running against a TTY without `--reveal` exits 1 with a stderr
  message pointing at the flag. This is a deliberate behavior change from
  v0.1.0; scripts that piped output are unaffected.

### Security

- **T-001 mitigated.** A malicious `sops` binary earlier in PATH can no longer
  silently shadow the intended one; operators can pin an absolute path via
  env var or config.
- **T-004 mitigated.** A hung or hostile `sops` subprocess can no longer block
  himitsubako indefinitely; the 30-second timeout caps the worst case.
- **T-010 mitigated.** `.secrets.enc.yaml` is now mode `0600` regardless of
  umask, narrowing the local-disclosure window on multi-user systems.
- **T-018 mitigated.** `hmb get` no longer prints plaintext to a terminal by
  default. Shoulder-surfing and terminal scrollback exposure now require an
  explicit `--reveal` opt-in per invocation.
- ADR open question **OQ-4 closed**: TTY-aware reveal gate selected over
  config-driven defaults to keep script ergonomics intact while protecting
  interactive sessions.

[0.1.1]: https://github.com/originalrgsec/himitsubako/commits/v0.1.1

## [0.1.0] - 2026-04-11

First rescoped release: the SOPS track ships standalone.

v0.1.0 was originally planned as the full multi-backend release (SOPS, macOS Keychain, Bitwarden CLI, env, direnv, pydantic-settings source, docs site, PyPI publish). After Sprint 1 shipped the SOPS track end-to-end, the version was rescoped down to "SOPS works standalone" so that later multi-backend work lands in v0.2.0 and the public PyPI release lands in v0.3.0. See the project PRD for the new phasing.

This is not yet on PyPI. The public release target is v0.3.0 (HMB-S016).

### Added

- `SecretBackend` protocol — `@runtime_checkable` structural typing contract with `get`, `set`, `delete`, `list_keys`, and a `backend_name` property. No `rotate` method in the protocol; credential-level rotation is `set(key, new_value)` and age-key rotation is the `hmb rotate-key` CLI command.
- `HimitsubakoConfig` pydantic model with frozen sub-configs (`SopsConfig`, `KeychainConfig`, `BitwardenConfig`, `EnvConfig`). v0.1.0 only routes the `sops` backend; other `default_backend` values parse but fail fast at CLI dispatch.
- `find_config()` walks up the directory tree to locate `.himitsubako.yaml`.
- `load_config()` parses YAML via `yaml.safe_load` and wraps all errors in `ConfigError`.
- Error hierarchy: `HimitsubakoError > BackendError > SecretNotFoundError`, plus `ConfigError`.
- SOPS + age backend: `get`, `set`, `delete`, `list_keys` via `sops` subprocess; atomic writes via tempfile-plus-rename inlined in the backend.
- `hmb init` — creates an age keypair (via `age-keygen`) if absent, writes `.sops.yaml`, `.envrc`, `.secrets.enc.yaml` (SOPS-encrypted empty file), and `.himitsubako.yaml`. Idempotent; `--force` to overwrite.
- `hmb get <key>` — prints the decrypted value to stdout. Exits 1 with a message to stderr if the key is not found.
- `hmb set <key>` — masked prompt by default; `--value <v>` for scripting.
- `hmb list` — prints all key names managed by the configured backend.
- `hmb rotate-key --new-key <path>` — updates `.sops.yaml` recipients and re-encrypts the project's SOPS file via `sops updatekeys`. `--dry-run` prints the plan without executing.
- Python API: `himitsubako.get()`, `set_secret()`, `list_secrets()` with config-driven backend resolution. Fallback chain: `.himitsubako.yaml` > `.sops.yaml` > read-only env var fallback.
- 16 story files in `docs/stories/` covering the v0.1.0 → v0.3.0 roadmap (Sprint 1 through Sprint 3).

### Security

- `SecretNotFoundError` excludes credential key names from its string representation; the missing key is still accessible programmatically via `err.key`.
- Broad `except` in config loading narrowed to `ValueError | TypeError`.
- `types-PyYAML` added for static analysis confidence on YAML parsing paths.
- SOPS backend tests assert that credential values do not appear in captured output.
- `hmb set` masks prompted input via `click.prompt(hide_input=True)`.
- `yaml.safe_load()` used exclusively (no `yaml.load` or `yaml.unsafe_load`).

### Known Limitations (v0.1.1 hardening targets)

- `hmb get` prints the full plaintext value to stdout with no `--reveal` gate. Redacted-by-default output is the top v0.1.1 priority.
- `.secrets.enc.yaml` is written with the default umask (usually 0644) rather than an explicit 0600 chmod.
- The SOPS backend resolves `sops` via PATH only and does not set a subprocess timeout.

### Deferred

| Feature | Deferred to | Story |
|---|---|---|
| First-class env backend (CLI-routable) | v0.2.0 | HMB-S007 |
| macOS Keychain backend | v0.2.0 | HMB-S008 |
| Bitwarden CLI backend | v0.2.0 | HMB-S009 |
| direnv integration helper | v0.2.0 | HMB-S010 |
| pydantic-settings source | v0.2.0 | HMB-S011 |
| Per-credential backend routing | v0.3.0 | HMB-S012 |
| Real-binary integration tests | v0.3.0 | HMB-S013 |
| CI pipeline (GitHub Actions) | v0.3.0 | HMB-S014 |
| mkdocs documentation site | v0.3.0 | HMB-S015 |
| PyPI publication | v0.3.0 | HMB-S016 |

[0.1.0]: https://github.com/originalrgsec/himitsubako/commits/v0.1.0
