# Cyberbase Agent Charter

This repository is **Cyberbase** (`cybersader.com`), a public, version-controlled cybersecurity and knowledge-engineering vault authored in Obsidian and published via the external [cyberbaser](https://github.com/cybersader/cyberbaser) pipeline (Quartz v4.5.2).

Every human contributor and automated agent working in this vault must follow these invariants.

## 1. Purpose and Audiences

Cyberbase serves three connected missions:

1. **Enterprise and organizational security:** Practical guidance, architectures, detection engineering, IR, IAM, and GRC-in-Markdown (`📁 05 - Organizational Cyber/`, `📁 03 - Curations, Stacks/`, `📁 06 - Learning, Notes/`, `📁 53 - Cybersader GRC Tools/`).
2. **Personal OpSec and digital stewardship ("Cybersade"):** Actionable privacy, homelab, family safety, and intentional internet living (`📁 07 - Cybersader Arsenal/`, `📁 50 - Cybersade/`).
3. **Knowledge engineering and replicable cyber wikis:** Polyhierarchical organization (SEACOW(r)), Obsidian workflows, starter vaults, and human plus agent co-authorship (`📁 10 - My Obsidian Stack/`, `📁 51 - Cyberbase/`, `📁 52 - Obsidian Starters & Templates/`, `📁 54 - Obsidian Vault Organization/`).

**Public vs private boundary:** Personal life notes, private journals, and work-internal material belong in the private `bng` vault, not in this public repository.

## 2. Live Publishing Architecture (Era 3)

- **Vault-only repo:** No static site renderer lives here. CI clones `cybersader/cyberbaser` at a reviewed commit SHA pinned across `.github/workflows/publish-site.yml`, `.github/workflows/ofm-check.yml`, `.github/workflows/trust-gate.yml`, and `.github/workflows/decision-ledger-record.yml`.
- **Site configuration:** `.cyberbaser/site.yml`, `.cyberbaser/site.css`, and `.cyberbaser/favicon.png` configure `cybersader.com`.
- **Default-deny publish boundary (`publish.yml`):**
  - Notes are published only if matched by `publish.yml`'s `allow` folder globs or if frontmatter sets `cb-publish: true` (outside allowlisted folders, an explicit `slug:` is also required).
  - `cb-publish: false` and `publish: false` always deny.
  - Legacy `publish: true` frontmatter is **ignored** as a grant. Do not rely on it.
- **Homepage contract (`README.md`):** `README.md` (`slug: index`, `cb-publish: true`) is the live homepage of `cybersader.com`. Keep `<div id="cyberbase-intro" ...>` intact; `.github/scripts/place-home-actions.mjs` asserts its exact placement during site builds.

## 3. Hard Safety Invariants for Agents

1. **Published URL continuity (R23):** `.cyberbaser/url-baseline.xml` (canonical published URLs) and `.cyberbaser/publish-legacy-urls.json` (Obsidian Publish cutover snapshot) are enforced in CI. **Never rename, move, or delete a published note** without planning the corresponding redirect or owner sign-off.
2. **OFM round-trip integrity (R12):** Make targeted, minimal edits. **Never re-serialize entire Markdown files** through a formatter or AST dumper. Preserve wikilinks (`[[...]]`), embeds (`![[...]]`), callouts (`> [!type]`), Obsidian comments (`%% ... %%`), and existing frontmatter key order so `ofm-check` reports `clean`.
3. **No colons in tags:** Never put URLs or colons (`:`) inside `tags:` frontmatter arrays. Quartz derives directory paths from tags, and any emitted path containing `:` fails CI on Windows safety checks.
4. **Valid YAML tags only:** Never prefix YAML list items under `tags:` with `#` (write `tags: [cybersecurity]`, not `tags: ["#cybersecurity"]`). Use lowercase `snake_case` or nested `parent/child` paths consistent with SEACOW(r).
5. **Trust gate caps (`.cyberbaser/trust.yml`):** For automated agent PRs targeting `quick-review` or future `auto-merge`, keep each PR to at most **60 non-blank changed lines** and **5 files**, touch only `tags` and `updated` in frontmatter unless explicitly reviewed, and cite a source URL whenever adding more than 25 net prose words.
6. **Governance files are human-reviewed:** Changes to `.cyberbaser/trust.yml`, `publish.yml`, `.cyberbaser/url-baseline.xml`, `.cyberbaser/site.yml`, `.github/workflows/`, and `.github/CODEOWNERS` always require explicit maintainer review.

## 4. Vault Naming and Organization Conventions

- **Canonical note pattern:** Folder Notes in Title Case (`Folder Name/Folder Name.md`), with local assets in a sibling `_attachments/` folder.
  - Note: `📁 54 - Obsidian Vault Organization/.claude/KNOWLEDGE_BASE_PHILOSOPHY.md` describes `SCREAMING_SNAKE_CASE.md` for standalone software/research KBs. Inside Cyberbase itself, **Title Case folder notes win**.
- **Capture vs Output (SEACOW(r)):** Keep raw captures (`⬇️ Clippings/`, `⬇ INBOX, DROPZONE/`, `🕸️ UNSTRUCTURED/`, `CybersaderNotion/`) separate from polished Output pillars. Do not add new `# DROP` sections or nested dropzone folders inside published Output pillars; instead promote captured material into structured notes.
- **No bloat or stubs:** Update existing notes in place instead of appending chronological "UPDATE:" notes. Do not create empty placeholder stubs unless building an explicit scaffold with real content planned immediately.

## 5. Multi-Agent Fleet Guidelines

When running parallel agents across this vault (triage, hygiene, link repair, or pillar synthesis):

- **Read-only triage before destructive moves:** Classify backlog files (`Promote`, `Merge`, `Move to bng`, `Archive`, `Expand`) and verify `url-baseline.xml` impact before moving any file.
- **Shard by top-level folder or pillar:** Give each parallel worker a disjoint file set so edits never collide.
- **Small, auditable commits or PRs:** Prefer small scoped batches (respecting `trust.yml` caps for PRs) that exercise `ofm-check`, `trust-gate`, and `decision-ledger` cleanly.
- **No AI attribution:** Never add AI tools or models as authors, co-authors, or generators in commits, PRs, or notes.
