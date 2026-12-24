# Dependency Review — December 2026

This document records the most recent dependency refresh: versions, the security advisories it closes, and upstream release-note guidance relevant to this codebase.

## Runtime Dependencies

| Package | Previous floor | New spec | Why |
| --- | --- | --- | --- |
| `requests` | `>=2.32.3` | `>=2.34.2,<3` | 2.32.3 is affected by CVE-2024-47081 (`.netrc` credential leak, fixed 2.32.4) and CVE-2026-25645 (insecure temp file reuse in `extract_zipped_paths`, fixed 2.33.0). |
| `urllib3` *(transitive, now explicit)* | unconstrained (`requests` allows `>=1.21.1`) | `>=2.8.0,<3` | Old 2.x releases carry multiple high-severity advisories: decompression-bomb DoS (CVE-2025-66471, CVE-2025-66418, CVE-2026-21441), cross-origin header leaks (CVE-2023-43804, CVE-2026-44431), HTTPS-proxy TLS config ignored (CVE-2026-97687, fixed 2.8.0), unbounded chunk-size line (CVE-2026-97689, fixed 2.8.0). |
| `pydantic` | `>=2.5.0` | `>=2.14.4,<3` | Latest 2.x; 2.14 drops Python 3.9 (we require 3.10+). |
| `click` | `>=8.1.0` | `>=8.5.1,<9` | Latest 8.x. Upper bound kept: click 9.0 removes the old parser. |
| `rich` | `>=13.7.0` | `>=15.0.0,<16` | Latest release. |
| `python-dotenv` | `>=1.0.1` | `>=1.2.4,<2` | 1.0.1 is affected by CVE-2026-28684 (symlink following in `set_key`, fixed 1.2.2). |
| `beautifulsoup4` | `>=4.12.0` | `>=4.15.0,<5` | Latest release. |

## Development Dependencies

| Package | Previous | New | Notes |
| --- | --- | --- | --- |
| `pytest` | `>=8.0.0` | `>=9.2.0,<10` | 8.x < 9.0.3 affected by CVE-2025-71176 (insecure tmpdir). |
| `pytest-cov` | `>=4.1.0` | `>=7.1.0` | |
| `pytest-mock` | `>=3.12.0` | `>=3.17.0` | |
| `ruff` | `>=0.3.0` | `>=0.17.8` | |
| `mypy` | `>=1.8.0` | `>=2.5.0,<3` | See mypy 2.x notes below. |
| `types-requests` | `>=2.31.0` | `>=2.33.0.20261030` | |
| `hatchling` *(build)* | unpinned | `>=1.27` | Supports PEP 639 `license = "MIT"` string syntax used in `pyproject.toml`. |

All new versions show **no known advisories in OSV** at the time of review, and the suite (123 tests, 80.6% coverage) passes with `DeprecationWarning`/`PendingDeprecationWarning` promoted to errors.

## Release-Note Best Practices

Gathered from upstream changelogs; items marked ✅ were verified against this codebase.

- **urllib3 2.8** — configure HTTPS forwarding proxies with `proxy_ssl_context` (plus `proxy_assert_hostname`/`proxy_assert_fingerprint`) rather than relying on the main TLS context; an empty `Retry(allowed_methods=...)` collection is deprecated. ✅ No direct proxy or `Retry` usage in `src/`.
- **pydantic 2.11–2.14** — don't access `model_fields` / `model_computed_fields` on *instances* (use the class); invalid `@model_validator(mode="after")` signatures now warn; passing a dict to `Examples` is deprecated. ✅ No affected usage.
- **click 8.5 / 9.0** — colorama is no longer a dependency; `get_binary_stream()`/`get_text_stream()` are deprecated; 9.0 removes the old parser and deprecates non-identifier parameter names. ✅ No affected usage; `<9` cap retained until a migration is planned.
- **mypy 2.x** — `--local-partial-types` and `--strict-bytes` are now on by default, `--allow-redefinition` semantics changed, Python 3.9 targets dropped, and since 2.4 the Ruff-based native parser is default (variable type comments on `for`/`with` are ignored). ✅ `mypy src/` passes cleanly; use `native_parser = false` only if a parser regression appears.
- **pytest 9.x** — overlapping path args are de-duplicated (use `--keep-duplicates` to opt out); class-scoped fixtures defined as instance methods warn (use `@classmethod`); `-c` errors on missing/invalid config paths; async tests fail without a plugin. ✅ Suite passes.

## Maintenance Process

- Dependabot opens weekly PRs for `pip` and `github-actions` (see `.github/dependabot.yml`).
- `Security Scan` runs Bandit and `pip-audit` on push, PR, and weekly.
- Before raising floors, read release notes for breaking changes and run the suite with deprecations as errors (see `CONTRIBUTING.md`).
