# Changelog

All notable changes to this project are documented here. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), versions: [SemVer](https://semver.org/).

## [Unreleased]

### Changed
- README: live link and CI badge under the title, a "Result" section with counts from
  `data/wbo.json` and `data/realization.json`, a note on edition years, the author role and the
  same data summary in Polish.
- README and the package description in `pyproject.toml` no longer say that every number links
  to its source: every project, and every edition with announced results, links to its page on
  the official platform, and totals are computed from those rows.

### Fixed
- Parser hardening after an external code review (8 edge cases): dot thousands separators in
  costs, comma before time in Polish timestamps, calendar validation of `DD.MM.YYYY` dates,
  archive links without trailing slash, `project-nr`/`project_nr` class variants, statistics
  fallback no longer concatenates all numbers, schedule steps without a space after the number
  and with 1-digit day/month.
- Page template no longer claims that every number links to a source: the meta description and
  the lead now say that every project, and every edition with announced results, has a link to
  the official source, and that totals are computed by the generator. Covered by a renderer regression test.

## [0.1.0] — 2026-10-02

### Added
- Scraper for the official WBO platform (ballot lists, results, voting statistics, schedule,
  archive of previous editions) with polite throttling, OS trust store TLS and git-ignored raw cache.
- Static site generator: `docs/index.html` (no JavaScript, dark-mode aware, accessible tables)
  and `data/wbo_projects.csv`.
- Curated `data/realization.json` for dated public evidence about winning projects.
- Test suite with synthetic fixtures, `ruff`, `mypy --strict`, GitHub Actions CI.
