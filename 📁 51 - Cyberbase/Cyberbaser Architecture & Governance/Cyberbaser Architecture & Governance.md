---
aliases:
  - Cyberbaser Pipeline
  - Era 3 Cyberbase Architecture
tags:
  - initiatives/cyberbase
  - publishing/cyberbaser
date created: Friday, December 18th 2026, 12:30 pm
date modified: Friday, December 18th 2026, 12:30 pm
---

# Cyberbaser Architecture & Governance

This note documents the live **Era 3** architecture of Cyberbase (`cybersader.com`), which replaces earlier Notion-sync and custom Obsidian Publish DOM hacks (`publish.js` / `publish.css`) with a decoupled vault-only repository and an automated static publishing and PR governance pipeline.

## Architecture Overview

- **Vault-only repository:** `cybersader/cyberbase` holds Markdown notes, assets, `publish.yml`, `.cyberbaser/` policy/state, and `.github/workflows/`. No static-site renderer code is committed to the vault.
- **External pinned pipeline:** All projection, validation, rendering, trust routing, and decision-ledger tooling lives in [cybersader/cyberbaser](https://github.com/cybersader/cyberbaser) and is cloned at a reviewed commit SHA across all CI workflows.
- **Renderer:** Quartz `v4.5.2` configured via `renderers/quartz-cyberbase` and vault-local settings in `.cyberbaser/site.yml`, `.cyberbaser/site.css`, and `.cyberbaser/favicon.png`.
- **Homepage:** `README.md` (`cb-publish: true`, `slug: index`) is the live homepage, with source action placement handled statically at build time by `.github/scripts/place-home-actions.mjs`.

## Publishing Boundary & URL Continuity

1. **Default-deny allowlist (`publish.yml`):** Only notes inside allowlisted folders or explicitly marked `cb-publish: true` (with `slug:` outside allowlisted folders) are projected to the site. `cb-publish: false` and `publish: false` always deny; legacy `publish: true` flags are ignored.
2. **Published URL continuity (R23):** `.github/workflows/publish-site.yml` validates emitted output against `.cyberbaser/url-baseline.xml` via `cb-urlcheck.js` so no previously published URL silently 404s.
3. **Obsidian Publish cutover redirects:** `.cyberbaser/publish-legacy-urls.json` preserves the 2026-11-17 snapshot of legacy `cybersader.com` URLs so old links redirect cleanly (see `.cyberbaser/cutover-cybersader-com.md` for the cutover and rollback sheet).

## Contribution & Agent Governance

| Control | File | Purpose |
|---|---|---|
| **Agent Charter** | `AGENTS.md`, `CLAUDE.md` | Vault-wide operating rules for human and AI contributors |
| **OFM Integrity (R12)** | `.github/workflows/ofm-check.yml` | Detects re-serialization churn (`suspect`) and degraded Obsidian syntax (`damage`) on Markdown PRs |
| **Trust Gate** | `.cyberbaser/trust.yml`, `.github/workflows/trust-gate.yml` | Classifies PRs (`auto-merge`, `quick-review`, `full-review`, `reject`) using policy read strictly from `origin/$BASE_REF` |
| **Decision Ledger** | `.github/workflows/decision-ledger-capture.yml`, `.github/workflows/decision-ledger-record.yml`, `.cyberbaser/decision-ledger.jsonl` | Privilege-separated append-only log comparing gate routes against maintainer merge decisions |
| **Code Ownership** | `.github/CODEOWNERS` | Requires `@cybersader` review on governance, boundary, and CI files |

## Historical Notes

Earlier Obsidian Publish experiments (`basic_publish.*`, `github_publish.*`, `git_publish*`, `minimal_publish_*`, `properties_publish.js`, `v2_testing_publish.*`) are archived under `📁 98 - ARCHIVE/Legacy Obsidian Publish Experiments/`. Root `publish.css` and `publish.js` remain in place only until the Obsidian Publish cutover quiet period completes.
