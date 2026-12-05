# Changelog

All notable changes to this plugin are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this project
adheres to [Semantic Versioning](https://semver.org).

## [0.2.0](https://github.com/pkloehn1/karpathy-minimalism/compare/v0.1.0...v0.2.0) (2026-12-05)


### Features

* add shared when-to-ask rule to Pillar 7 ([797798a](https://github.com/pkloehn1/karpathy-minimalism/commit/797798ab2b149d3152ca92713545c1587ea29ad0))

## [0.1.0] - 2026-06-27

### Added
- `karpathy-guidelines` skill (open Agent Skills format): a behavioral conductor
  for agentic coding grounded in Andrej Karpathy's observations on LLM coding plus
  Anthropic's agent best-practices. The **Plan -> Generate -> Verify** loop with two
  always-on guardrails (minimalism, surgical) and an autonomy governor, organized as
  seven tagged pillars with one-line tests; an input-quality clarify behavior
  (surface under-specified or inconsistent input and ask); and two delegation seams
  — minimalism to `ponytail`, problem-framing to `thinking-tools` — with lite
  fallbacks.
- CI inherited from the techdocs-authoring template: manifest-driven SemVer release
  via release-please, structural validation of plugin/skill frontmatter, and CodeQL
  scanning of GitHub Actions workflows.
