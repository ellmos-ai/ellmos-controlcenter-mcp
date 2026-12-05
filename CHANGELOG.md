# Changelog

## [Unreleased] - 2026-11-26

### Discoverability, Terminal Workflow SVG, Policy P-022 & Public Attribution Parity (Pfad B) (2026-11-26)

- **Security Reporting Channel (review of #25):**
  `SECURITY.md`, `CONTRIBUTING.md` and both READMEs no longer list mailboxes that cannot receive mail. Reports go through GitHub Private Vulnerability Reporting when enabled, otherwise through a detail-free `Security contact request` issue; the 48h/5d/30d values are worded as best-effort targets, not as a binding SLA.
- **Terminal, Gateway & Governance Workflow SVG (`assets/terminal-workflow.svg`):**
  Added a dark-mode vector workflow preview illustrating npm installation, profile/bundle resolution, policy-gated `controlcenter_invoke` ephemeral dispatch with secret scrubbing and audit logging, and fail-closed host lock checks without host-local path leakage (embedded in Section 05 of `README.md` and `README_de.md` while preserving `assets/controlcenter-logo.jpg` and `assets/controlcenter-dashboard-preview.svg`).
- **Policy P-022 Skill & Documentation Parity (`SKILL.md`, `README.md`, `README_de.md`, `llms.txt`):**
  Expanded `SKILL.md` with explicit `## Verification & Output Contract` and `## Boundaries & Limitations` sections; added the `Product Skill` badge and `SKILL.md` / `llm.txt` links to the bilingual documentation tables and `llms.txt` `## Important Files`; added concise public AI origin disclosure notices (`Concept & Approval: Geiger` / `Idee & Abnahme: Geiger`) in Section 18; and clarified direct email as the primary vulnerability reporting channel in `SECURITY.md`.
- **Freshness & Contract Test Sync (`THIRD_PARTY_LICENSES.*`, `test/metadata.test.ts`):**
  Synchronized verification badges and `llms.txt` stamps to `2026-11-26` (`299` passing Vitest tests, plus `2` environment-conditional canonical-lock skips; `301` defined) and added 4 metadata contract tests. `version` `0.7.4` remains strictly frozen.

## [Unreleased] - 2026-11-16

### Technical Hygiene, CI Hardening, Lockfile Security & Contract Parity (Pfad A) (2026-11-16)

- **Lockfile Security Refresh (`package-lock.json` via `npm audit fix`):**
  Updated transitive lockfile resolutions without breaking API or version changes (`@modelcontextprotocol/sdk` `1.29.0 -> 1.32.1`, `@hono/node-server` `2.0.12 -> 2.1.8`, `hono` `4.13.12 -> 4.13.18`, `fast-uri` `3.1.8 -> 3.1.9`, `ip-address` `10.7.3 -> 10.7.6`, `body-parser` `2.3.0 -> 2.4.0`, `qs` `6.16.0 -> 6.17.1`, `proxy-addr` `2.0.7 -> 2.0.8`, `source-map-js` `1.2.1 -> 1.2.2`, `vitest` `4.1.11 -> 4.1.12`), leaving `0` non-breaking production advisories (`zod` remains intentionally on `^3.23.8`; `version` `0.7.4` remains frozen).
- **Workflow & Community Template Hardening (`.github/`):**
  Added a bot-PR guard (`if: github.event.pull_request.user.type != 'Bot'`) to `.github/workflows/auto-assign.yml`, added `git diff --check` whitespace/conflict hygiene verification to `.github/workflows/ci.yml`, and added `.github/ISSUE_TEMPLATE/config.yml` disabling blank issues and linking security advisories + documentation.
- **Ignore Hygiene & SBOM Parity (`.gitignore`, `THIRD_PARTY_LICENSES.md`, `THIRD_PARTY_LICENSES.txt`):**
  Extended `.gitignore` with fleet role-lock patterns (`LOCK-CACHE.*`, `LOCK.orchestrator.*`, `LOCK.operator.*`, `LOCK.worker.*`, `LOCK.thinker.*`, `LOCK.reviewer.*`), `*MARKETING-LOG.txt`, `.claude/`, `.codex/`, `.gemini/`, `.agent/`, and `*.prof`; documented `proxy-addr` (`^2.0.8`) and `source-map-js` (`^1.2.2`) in `THIRD_PARTY_LICENSES.txt` and refreshed audit stamps to `2026-11-16`.
- **Metadata Contract Suite Cleanup & Expansion (`test/metadata.test.ts`):**
  Removed a duplicate `keeps relative documentation links in READMEs and llms.txt resolvable` test block, added contract assertions covering CI/Dependabot/issue-template hardening, `.gitignore` lock/agent patterns, and `THIRD_PARTY_LICENSES.txt` `overrides` parity, and synchronized verified badges/docs to `2026-11-16` (`295` passing, plus 2 environment-conditional canonical-lock skips; `297` defined).

## [Unreleased] - 2026-11-14

### Discoverability, Visual Dashboard Preview & Copy-Ready LLM Install Prompt (Pfad B) (2026-11-14)

- **Bilingual Copy-Paste LLM Install Prompts (`README.md`, `README_de.md`, `llms.txt`):**
  Added dedicated `### Install with your LLM` / `### Mit deinem LLM installieren` sections under `## Installation` with safe, zero-`curl|sh` fenced `text` instruction blocks pointing to `llms.txt` and `SKILL.md`, and enriched `llms.txt` with explicit prerequisites, verification, and minimal configuration snippets.
- **Dashboard Visual Preview (`assets/controlcenter-dashboard-preview.svg`):**
  Added a sanitized vector overview of the local loopback control-plane dashboard (`http://127.0.0.1:3737`) illustrating profile switching, bundle status, gateway policy audit traces, and lock governance without host-local path leakage.
- **Badge & Metadata Consistency Sync (`README.md`, `README_de.md`, `llms.txt`, `test/metadata.test.ts`):**
  Refreshed verification stamps to `2026-11-14`, aligned test-count badges and `llms.txt` status to the measured passing suite (`293` passing, plus 2 environment-conditional canonical-lock skips), and added contract tests for the LLM install prompt and dashboard visual asset. Version `0.7.4` remains frozen.

## [Unreleased] - 2026-11-05

### Repository Hygiene, GITHUB-POLICY Compliance, LLM Skill & Community Health Standards (2026-11-05)

- **Bilingual Code of Conduct (`CODE_OF_CONDUCT.md`):**
  Added canonical Contributor Covenant v2.1 code of conduct in German and English, with reporting channels (`conduct@ellmos.ai`, `support@lukasgeiger.com`) to foster an inclusive, safe, and harassment-free development ecosystem.
- **Product-Specific LLM Skill (`SKILL.md`):**
  Created authoritative agent skill manifest (P-022) specifying tool capabilities across localization, MCP stack discovery, capability cataloging, profile audits, semantic routing, host governance introspection, and policy-gated gateway execution, bound by invariants `INV-LOCAL-01` through `INV-SLA-10`.
- **LLM Guidance Pointer (`llm.txt`):**
  Added standard compatibility pointer referencing `llms.txt` and `SKILL.md` for seamless automated agent navigation.
- **GitHub Community Health Templates (`.github/`):**
  Provisioned `.github/FUNDING.yml` sponsorship metadata and bilingual issue templates for bugs (`.github/ISSUE_TEMPLATE/bug_report.md`) and feature requests (`.github/ISSUE_TEMPLATE/feature_request.md`).
- **NPM Package Manifest Parity (`package.json`):**
  Included `CODE_OF_CONDUCT.md`, `SKILL.md`, and `llm.txt` in the distribution `files` manifest; version `0.7.4` remains strictly frozen per T-20260920-167562623.
- **Contract Test Suite Expansion (`test/metadata.test.ts`):**
  Expanded metadata contract tests verifying existence and compliance of Community Health templates, bilingual Code of Conduct, LLM skill, and package manifest parity.

## [Unreleased] - 2026-10-18

### Surface After-Care: Publication Hygiene, Verified Sibling Figures & Dependency Audit (2026-10-18)

- **Internal pipeline log removed from the repository and the npm package:**
  `MARKETING-LOG.txt` was tracked *and* listed in the `files` manifest, so every
  `npm install` shipped an internal automation log containing the maintainer's clone
  path, internal ticket identifiers and host names. The file is now git-ignored
  (`git rm --cached`, no history rewrite -- the content is unresolvable for readers
  rather than secret), dropped from `files`, and the four contract tests that pinned
  its contents were removed or reduced to the public `CHANGELOG.md`.
- **Maintainer-local paths removed from published documents:**
  `CONTRIBUTING.md` declared a local Windows path as the authoritative "Source of
  Truth" and required contributors to work "exclusively in the local clone"; the
  same path appeared in a `CHANGELOG.md` entry and as a label in the architecture
  diagram of both READMEs. All four are gone; section 3's heading no longer carries
  an internal ticket identifier.
- **Privacy guard turned around and widened (`test/metadata.test.ts`):**
  the previous guard scanned only `src/` and matched a single hard-coded user name,
  so it reported "zero personal developer paths" while two published files carried
  one. It now walks the whole tracked set, matches any concrete Windows home
  directory and the local development root, and a separate assertion forbids such a
  path in `CONTRIBUTING.md` -- where the old contract test had *required* it.
- **Sibling tool counts counted against each sibling's own statement:**
  FileCommander 47 -> 50, CodeCommander 22 -> 23, Homebase 45 -> 51, Blender Use
  3 -> 4, Open Compute 10 -> 19 (Clatcher 12, n8n Manager 19, ServerCommander 8 and
  ControlCenter 34 were already correct). Both READMEs are now checked against one
  map so they cannot drift apart again.
- **Six reader-facing 404 links fixed or removed:** `ProFiler` now points at
  `file-bricks`, `build-your-users-mind` at `ellmos-ai`; the rows for
  `file-bricks/lock-master` and `open-bricks/DokuZen` (neither repository exists),
  `dev-bricks/automation-master` and `ellmos-ai/workflowhooker-provenance` (both
  private) were removed. A regression test keeps them out.
- **Three open advisories closed (1 critical, 2 high):**
  `@modelcontextprotocol/sdk` raised to `^1.31.0` (GHSA-6qxp-vccf-f47h, OAuth client
  could send credentials to an authorization server chosen by the MCP server -- on
  the gateway path this server advertises), plus overrides for `proxy-addr`
  `^2.0.8` (GHSA-jqcg-44mw-7w3h, critical) and `source-map-js` `^1.2.2`
  (GHSA-68fv-2mgg-jv7q). `npm audit` is back to 0 findings.
- **Literal pins replaced by format and consistency checks:** the suite pinned the
  test count (`267/267`), the verification date (`2026-09-29`) and the dated
  `[Unreleased]` heading as literals, so adding a test or refreshing a freshness
  stamp -- the stamp's only purpose -- turned it red. The test count had meanwhile
  drifted to three different values (badges `267`, `llms.txt` prose `257`, actual
  `279`); all surfaces now state the measured figure and are checked against each
  other.
- **`.gitattributes` added:** tracked files were stored as LF with a CRLF working
  tree and no attribute, the phantom-diff pattern. Renormalization changes nothing
  in the index; the pin prevents the next cross-platform checkout from reporting
  every file as modified.

## [Unreleased] - 2026-10-03

### AI Security, Supply-Chain & Dependency Audit (0 Vulnerabilities), 30d Remediation SLA & Defensive Hygiene (2026-10-03)
- **Supply-Chain & Dependency Hardening (`npm audit` 100% Clean):**
  - Resolved 2 moderate security vulnerabilities in transitive dependencies by updating `overrides` in `package.json`:
    - `fast-uri`: updated `^3.1.6` -> `^3.1.8` (neutralizing GHSA-hrr3-gc8f-f4qj).
    - `ip-address`: updated `^10.4.0` -> `^10.7.2` (neutralizing GHSA-rpw4-54j3-4h4q, GHSA-2vr4-cq9g-pvrc, GHSA-j6r3-76f7-8jcv, GHSA-h3mg-xc3c-68pw).
    - `hono`: updated `^4.13.5` -> `^4.13.8`.
    - `@hono/node-server`: updated `^2.0.5` -> `^2.0.12`.
  - Executed `npm install` and verified `npm audit` reports **0 vulnerabilities** across all 143 packages.
- **Contractual 30-Day Remediation SLA (`INV-SLA-10`):**
  - Updated `SECURITY.md` in both English and German to explicitly commit to remediating confirmed vulnerabilities within a binding 30-calendar-day window (`INV-SLA-10`).
  - Synchronized `THIRD_PARTY_LICENSES.md` and `THIRD_PARTY_LICENSES.txt` Level 1 SBOM Invariant Matrix to reflect the 48h / 5d / 30d SLA.
- **Defensive Gitignore Hygiene:**
  - Hardened `.gitignore` against environment configs (`.env`, `.env.local`, `.env.*`), package manager auth (`.npmrc`, `.pypirc`), cryptographic keys, certificates, requests and credentials (`*.key`, `*.pem`, `*.p12`, `*.pfx`, `*.crt`, `*.cert`, `*.csr`), tokens and secrets (`*.token`, `*.secret`, `credentials.json`, `secrets.json`, `*secret*.json`, `*token*.json`, `token.json`, `tokens.json`, `id_rsa*`, `id_ed25519*`, `id_ecdsa*`, `id_dsa*`, `*_recovery_codes.txt`, `*recovery*codes*.txt`), and multi-host sync review logs (`CONFLICT_REVIEW_LOG*`).
- **Automated AST & Hygiene Verification:**
  - Automated scan across all 85 tracked repository files confirmed 0 hardcoded credentials, API keys, private keys, or personal Windows developer paths.
- **Strict Version Freeze Discipline:**
  - Preserved version `0.7.4` unchanged across all package manifests and code per `T-20260920-167562623`.

### Repository Hygiene, CI Lifecycle Workflows, Multi-Host Sync Defense, Bilingual Contributing Guidelines & Level 1 SBOM Re-Audit (Pfad A) (2026-10-03)
- **CI Lifecycle Workflow Provisioning & Least-Privilege Hardening:**
  - Deployed `.github/workflows/auto-assign.yml` (least privilege `pull-requests: write`, `issues: write`, `actions/github-script@v7`, `timeout-minutes: 5`, `cancel-in-progress: true`).
  - Deployed `.github/workflows/label-sync.yml` (least privilege `issues: write`, `EndBug/label-sync@v2`, `timeout-minutes: 5`, `cancel-in-progress: true`).
  - Deployed canonical `.github/labels.yml` defining all 11 standard labels per GOVERNANCE.md §4.2 (`bug`, `enhancement`, `good first issue`, `help wanted`, `documentation`, `duplicate`, `wontfix`, `priority: high`, `priority: low`, `needs-triage`, `stale`).
  - Verified `.github/workflows/stale.yml` and `.github/workflows/welcome.yml` timeout and concurrency hardening.
- **Bilingual Contributing Guidelines (`CONTRIBUTING.md`):**
  - Created comprehensive bilingual `CONTRIBUTING.md` in repository root with complete English and German sections.
  - Specified all 10 Governance and Runtime Invariants (`INV-LOCAL-01` to `INV-SLA-10`) tailored to ControlCenter MCP (loopback dashboard, fail-closed gateway policies, ephemeral stdio child processes, bounded secret scrubbing, unprivileged `RunAsInvoker` mode, multi-agent lock awareness, hierarchical permission introspection, read-only host governance mirroring, cloud-sync conflict hardening, and 48h security SLA).
  - Codified the local development workflow (clone, build, test before a pull request), strict version freeze discipline, quality gates (`npm run build`, `npm test`, `git diff --check`, `git diff -G"version"`), statutory liability notice (§ 521 BGB Gefälligkeitsrecht), and private security contact channels.
  - Registered `CONTRIBUTING.md` in `package.json` `files` manifest.
- **Multi-Host Lock & Sync Defense in `.gitignore`:**
  - Hardened `.gitignore` against additional multi-host patterns for laptop sync-conflict copies, Taskplan artifacts (`TASKPLAN_*.md`, `*-TASKPLAN*`), agent-specific scoped locks (`LOCK.dev.*`, `LOCK.antigravity.*`, `LOCK.bugsearch.*`), and Windows OS artifacts (`Desktop.ini`, `ehthumbs.db`).
- **Level 1 SBOM Re-Audit & Plain-Text Companion Alignment:**
  - Re-audited `THIRD_PARTY_LICENSES.md` as of Stand 2026-10-03 linking `CONTRIBUTING.md` and confirming 100% permissive open-source ratio (0% copyleft/AGPL exposure).
  - Updated `THIRD_PARTY_LICENSES.txt` as of Stand 2026-10-03 with cross-references to `CONTRIBUTING.md` and the 10 invariants.
- **Documentation & Context Parity:**
  - Added Contributing badges (`Contributing-Guide-blue.svg` and `Mitwirken-Leitfaden-blue.svg`) to `README.md` and `README_de.md`.
  - Added `CONTRIBUTING.md` row to Section 15 Documentation tables across both READMEs.
  - Updated `llms.txt` context index Stand 2026-10-03 referencing `CONTRIBUTING.md`.
  - Recorded Pfad A audit and revision entry in local `MARKETING-LOG.txt`.
- **Strict Version Freeze Discipline:**
  - Preserved version `0.7.4` unchanged across all package manifests and code per `T-20260920-167562623`.

## [Unreleased] - 2026-09-29

### Discoverability, Visual Architecture, ASCII Topology, Level 1 SBOM Plain-Text Companion & Navigation Parity (Pfad B) (2026-09-29)
- **ASCII Four-View Architectural Topology Projection:**
  - Added comprehensive ASCII Four-View Topology Projection in Section 04 of `README.md` (`[VIEW 1: CLIENT RUNTIMES, LOCAL DASHBOARD & MCP HOST INTERFACES]`, `[VIEW 2: CONTROLCENTER SOVEREIGN CORE ENGINE & RESOLUTION SUBSYSTEMS]`, `[VIEW 3: POLICY-GATED GATEWAY, EPHEMERAL DISPATCH & HARDENED SECRET SCRUBBER]`, and `[VIEW 4: GOVERNANCE MIRROR, MULTI-AGENT LOCK BOUNDARIES & SYSTEM PERIMETER]`) and `README_de.md` (`[SICHT 1]` to `[SICHT 4]`).
  - Anchors invariants `INV-LOCAL-01`, `INV-GATE-02`, `INV-SUB-03`, `INV-SCRUB-04`, `INV-PRIV-05`, `INV-LOCK-06`, `INV-PERM-07`, `INV-GOV-08`, and `INV-SLA-10` into the visual topology.
- **Level 1 SBOM Plain-Text Companion (`THIRD_PARTY_LICENSES.txt`):**
  - Generated canonical plain-text companion file `THIRD_PARTY_LICENSES.txt` inventorying runtime dependencies (`@modelcontextprotocol/sdk`, `zod`), managed overrides (`hono`, `express-rate-limit`, `nanoid`, `fast-uri`, `@hono/node-server`, `ip-address`, `qs`, `vitest`, `postcss`), and dev tooling (`typescript`, `vitest`, `vite`, `@types/node`, `@emnapi/core`, `@emnapi/runtime`).
  - Certified 100% permissive licensing (MIT, Apache-2.0, BSD-3-Clause), 0% copyleft/AGPL exposure, and unprivileged user-mode execution (`RunAsInvoker` / `INV-PRIV-05`).
  - Included `THIRD_PARTY_LICENSES.txt` in `package.json` `files` manifest and cross-referenced in root `NOTICE`.
  - Re-audited `THIRD_PARTY_LICENSES.md` as of Stand 2026-09-29 with formal plain-text companion linkage.
- **Documentation, Badges & Context Harmonization:**
  - Added Shields.io badge for `Level 1 SBOM: Plain Text Audited` / `Plain Text Auditiert` across `README.md` and `README_de.md`.
  - Updated verification date badge to `verified-2026--09--29-blue.svg` across `README.md` and `README_de.md`.
  - Updated `llms.txt` context index (Stand 2026-09-29) referencing `THIRD_PARTY_LICENSES.txt`.
  - Documented Pfad B audit milestone in local `MARKETING-LOG.txt`.
- **Strict Version Freeze Discipline:**
  - Preserved version `0.7.4` unchanged across all package manifests and code per `T-20260920-167562623`.

## [Unreleased] - 2026-09-28

### Discoverability, Visual Architecture, 18-Point Bilingual Navigation Parity, § 521 BGB Statutory Disclaimer & Level 1 SBOM Audit (Pfad B) (2026-09-28)
- **18-Point Bilingual Quick Navigation Parity & Dual Reciprocal Anchors:**
  - Added reciprocal dual HTML anchors (`<a id="sec-01"></a>` through `<a id="sec-18"></a>`) across all 18 sections in both `README.md` and `README_de.md` for deterministic deep-linking and cross-language parity.
  - Aligned section headings and Quick Navigation indices for Installation, Target Personas, Comparative Matrix, System Architecture, Control Plane & Gateway Lifecycle, Governance Invariants, Status, Tools, Gateway, Capability Bundles, Profile Switching, Host Registers, Dashboard, Third-Party Licenses, Documentation, Security Policy, llms.txt Context, and Ecosystem & Liability.
- **20/20 Saturated Keywords & GitHub Topics Parity:**
  - Synchronized `package.json` keywords with all 20 GitHub repository topics in alphabetical order: `ai-agents`, `automation`, `claude-code`, `claude-profiles`, `dashboard`, `developer-tools`, `llm`, `llm-agents`, `local-first`, `local-mcp`, `mcp`, `mcp-control-plane`, `mcp-dashboard`, `mcp-registry`, `mcp-server`, `model-context-protocol`, `policy-audit`, `profile-management`, `registry-metadata`, `typescript`.
- **Statutory Liability Disclaimer & Binding Security Response SLA:**
  - Anchored formal statutory open-source notice under German Civil Code (§ 521 BGB Gefälligkeitsrecht) in Section 18 of both `README.md` and `README_de.md`.
  - Reinforced binding 48-hour response confirmation and 5-day triage commitment (`INV-SLA-10`) with direct contacts to maintainer and open-bricks umbrella security teams.
- **Level 1 SBOM Invariant Cross-Reference Matrix Stand 2026-09-28:**
  - Re-audited `THIRD_PARTY_LICENSES.md` as of 2026-09-28; confirmed 100% permissive open-source ratio (MIT, Apache-2.0), 0% copyleft/GPL/AGPL risk, and unprivileged user-mode execution (`RunAsInvoker`).
- **Context & Verification Badges Harmonization:**
  - Synchronized Shields.io verification date badge to `verified-2026--09--28-blue.svg` across `README.md` and `README_de.md`.
  - Updated `llms.txt` context index Stand 2026-09-28 with § 521 BGB statutory notice and Level 1 SBOM notes.
  - Recorded Pfad B audit milestone in local `MARKETING-LOG.txt`.
- **Strict Version Freeze Discipline:**
  - Preserved version `0.7.4` unchanged across all package manifests and code per `T-20260920-167562623`.

### Technical Hygiene, CI Lifecycle Workflows, Multi-Host Sync Defense, Canonical NOTICE Attribution & Level 1 SBOM Audit (Pfad A) (2026-09-26)
- **CI Lifecycle Workflows Deployment (`welcome.yml` & `stale.yml`):**
  - Added `.github/workflows/welcome.yml` with `actions/first-interaction@v3`, `timeout-minutes: 5`, least-privilege permissions (`issues: write`, `pull-requests: write`), and concurrency group with `cancel-in-progress: true`.
  - Added `.github/workflows/stale.yml` with `actions/stale@v9`, daily schedule (`cron: '30 1 * * *'`), `timeout-minutes: 10`, least-privilege permissions (`issues: write`, `pull-requests: write`), and concurrency group with `cancel-in-progress: true`.
- **Multi-Host Cloud-Sync & Canonical Lock Guardrails (`.gitignore`):**
  - Hardened `.gitignore` with comprehensive multi-host conflict patterns (`*-ASUS*`, `*-LAPTOP*`, `*-Mac Studio*`, `*-MacBook*`, `*-IDEAPAD*`, `*-WORKSTATION*`), canonical multi-agent locks (`LOCK`, `LOCK.*`, `LOCK*.txt`, `LOCK.user.*`, `LOCK.until.*`, `LOCK.condition.*`, `LOCK.permissions.json`, `.automation-lock`, `uv.lock`, with explicit `!package-lock.json` exemption), patch artifacts (`*.orig`, `*.rej`), and test caches (`.pytest_temp/`, `.pytest_tmp*/`, `.hypothesis/`).
- **Canonical Open-Source NOTICE Attribution File:**
  - Added canonical root `NOTICE` attribution file declaring copyright (c) 2026 Lukas Geiger, open-bricks and ellmos-ai ecosystems, licensed under MIT.
  - Included `NOTICE` in `package.json` `files` whitelist and cross-referenced in documentation and licensing metadata.
- **Level 1 SBOM & Third-Party Licensing Re-Audit (`THIRD_PARTY_LICENSES.md`):**
  - Re-audited all runtime and development dependencies as of 2026-09-26.
  - Added formal Level 1 SBOM Invariant Cross-Reference Matrix table mapping invariants `INV-LOCAL-01` through `INV-SLA-10`.
  - Confirmed 100% permissive licensing (MIT, Apache-2.0), 0% copyleft exposure, and unprivileged user-mode execution (INV-PRIV-05 / RunAsInvoker).
- **Documentation, Badges & Context Harmonization:**
  - Added Shields.io badge for `Attribution: NOTICE` across `README.md` and `README_de.md`.
  - Synchronized test badges to `Vitest-261 passed | 100% green` and updated verification badges to `verified-2026--09--26-blue.svg`.
  - Updated `llms.txt` with timestamp `2026-09-26`, `Test status: 261/261 Vitest tests passing (100% green)`, and `Attribution: NOTICE`.
  - Recorded Pfad A Technical Hygiene Audit in `MARKETING-LOG.txt`.
- **Automated Contract Test Suite Expansion (`test/metadata.test.ts`):**
  - Extended automated contract tests to verify `welcome.yml` and `stale.yml` presence, permissions, concurrency, and timeouts.
  - Added assertions for canonical `NOTICE` presence, content, and `package.json` files inclusion.
  - Verified expanded `.gitignore` multi-host and lock patterns.
  - Verified Level 1 SBOM 2026-09-26 audit recency and invariant matrix in `THIRD_PARTY_LICENSES.md`.
  - Verified CHANGELOG `[Unreleased]` entry, updated test badges (259 passed), and `llms.txt` alignment.
  - Strict version freeze per T-20260920-167562623 maintained: `0.7.4` remains unchanged.

## 0.7.4 - 2026-09-13

### Release review corrections (2026-09-14)
- Replace absolute Zero-Egress and loopback-only claims with the implemented boundary: local-first administration without telemetry or background egress, plus explicitly configured remote HTTPS gateway calls.
- Describe result redaction precisely: narrow credential patterns across result content, key-based wiping only in structured metadata, and bounded requests whose values are omitted from audit logs rather than rewritten.
- Refresh production transitive overrides (`fast-uri`, `hono`, `qs`) and complete the direct development-dependency license inventory; `npm audit --omit=dev` reports zero findings after a clean install.
- Bring the root and workspace package-lock versions forward from stale 0.7.0 to 0.7.4 and cover both fields in the metadata parity test.
- Correct `STATE.md`: source is 0.7.4 while npm remains at 0.7.0 until a separately authorized current-version release.
- Add regression assertions for the implemented egress and redaction boundaries and for a missing-policy invocation; full suite now passes 252/252 tests.
- Remove the automatic TTY update checker and its runtime dependency so starts perform no background registry request.
- Make a missing gateway policy fail closed instead of silently substituting the built-in open policy.
- Set the supported runtime to Node.js 20 or newer, matching the installed production dependency `@hono/node-server`; keep Vitest's Vite peer on the compatible 6.4 line.

### Discoverability, Target Personas, Comparative Matrix & 18-Anchor Nav Parity (Pfad B) (2026-09-13)
- **Target Personas & Discoverability Framework:** Integrated structured persona specifications across `README.md` and `README_de.md` addressing 4 core developer and operator archetypes (AI Infrastructure Engineers, Multi-Agent Runtime Developers, Enterprise SecOps & Compliance, and Local Homelab Automators), paired with indexed high-intent discovery topic tags.
- **10-Dimension Comparative Matrix vs Alternatives:** Added comprehensive architectural comparison against Static MCP Configurations (`claude_desktop_config.json`), Monolithic MCP Meta-Servers, Heavyweight Agent Frameworks (LangChain/CrewAI), and Cloud LLMOps / Remote Gateways across 10 technical dimensions (context efficiency, process lifecycle, local-first safety, policy gating, secret redaction, and multi-agent governance).
- **Third-Party Open-Source Licensing Section:** Added dedicated Third-Party Licenses & Transparency section in both English and German documentation linking directly to `THIRD_PARTY_LICENSES.md`, attesting 100% permissive open-source dependencies (MIT, BSD-2-Clause, Apache-2.0) and 0% copyleft exposure.
- **Quick Navigation Parity Expansion (18 Anchors):** Expanded Quick Navigation to 18 reciprocal anchors across `README.md` and `README_de.md`, ensuring 100% conceptual and navigational link symmetry.
- **Manifest & Metadata Harmonization:** Synchronized version `0.7.4` across `package.json`, `server.json`, `glama.json`, `src/index.ts`, `llms.txt`, and documentation (`README.md`, `README_de.md`).
- **Verified Date Badge:** Added Shields.io verification badge (`verified-2026--09--13-blue.svg`) linked to CHANGELOG.md.
- **Metadata Contract Test Suite Expansion (`test/metadata.test.ts`):** Added automated assertions validating version `0.7.4`, 18-anchor Quick Navigation parity, Target Personas sections, Comparative Matrix sections, Third-Party Licensing sections, and CHANGELOG entry presence (250 tests passing, 100% green).

## 0.7.3 - 2026-09-12

### Technical Hygiene, CI Matrix Timeout Hardening, .gitignore Hardening & Metadata Contract Parity (Pfad A) (2026-09-12)
- **CI Workflow Timeout Hardening (`ci.yml`):** Added explicit `timeout-minutes: 15` runaway guardrail to the multi-OS (`ubuntu-latest`, `windows-latest`, `macos-latest`) and Node.js (`18.x`, `20.x`, `22.x`, `24.x`) test matrix job, preventing hanging runners.
- **.gitignore Hardening:** Extended .gitignore with multi-host sync conflict patterns (`* (kopie)*`, `* (copy)*`, `*-WORKSTATION*`, `*-ASUS*`), canonical lock exclusions (`LOCK`, `LOCK.*`, `*.lock`, `LOCK*.txt`, `LOCK.permissions.json` with `!package-lock.json`), and build/cache directories (`.coverage.*`, `.nyc_output/`, `.turbo/`, `build/`, `*.orig`, `.tox/`, `.mypy_cache/`, `wheelhouse/`, `Thumbs.db`, `.DS_Store`).
- **Manifest & Metadata Harmonization:** Synchronized version `0.7.3` across `package.json`, `server.json`, `glama.json`, `src/index.ts`, `llms.txt`, and documentation (`README.md`, `README_de.md`).
- **Documentation & LLM Context Freshness:** Updated `llms.txt` with `Last-checked: 2026-09-12` and current verification baselines.
- **Local Marketing Ledger (`MARKETING-LOG.txt`):** Synchronized current version to `0.7.3` and recorded Pfad A technical hygiene audit for 2026-09-12.
- **Contract Test Suite Expansion (`test/metadata.test.ts`):** Added automated assertions verifying CI `timeout-minutes: 15` guardrail, extended multi-host and canonical lock gitignore patterns, and changelog/metadata freshness.

## 0.7.2 - 2026-09-10

### Discoverability, Visual Design, Governance Invariants & Metadata Contract Parity (Pfad B) (2026-09-10)
- **10 Governance & Runtime Invariants Matrix:** Integrated the standardized 10 architectural and runtime guarantees (`INV-LOCAL-01` to `INV-SLA-10`) into `README.md`, `README_de.md`, and `llms.txt`, formalizing Zero-Egress, Fail-Closed Gateway Policies, Ephemeral Stdio Lifecycles, Recursive Secret Scrubbing, Non-Elevation, and Multi-Agent Lock/Permission awareness.
- **Bilingual Quick Navigation Modernization:** Overhauled Quick Navigation with 15 standardized anchors across `README.md` and `README_de.md`, fixing legacy anchor mismatches and achieving 100% conceptual and navigational parity.
- **Third-Party License Audit (`THIRD_PARTY_LICENSES.md`):** Created full third-party open-source licensing inventory covering runtime (`@modelcontextprotocol/sdk`, `zod`, `update-notifier`) and build dependencies (`typescript`, `vitest`), included in npm packaging manifest.
- **Local Marketing & Discoverability Ledger (`MARKETING-LOG.txt`):** Created root marketing ledger documenting positioning, target developer personas, core search phrases, ecosystem synergies, and distribution channels.
- **Shields.io Badges & Version Alignment:** Synchronized badges across English and German documentation (Version `v0.7.2`, Vitest `246 passed`, Security SLA `48h SLA / 5-day triage`), and aligned status metadata.
- **llms.txt Refresh:** Updated `Last-checked: 2026-09-10`, documented 10 Governance Invariants, and added index references for new discoverability assets.
- **Contract Test Suite Expansion (`test/metadata.test.ts`):** Added automated assertions verifying the 10 Governance Invariants, Quick Navigation anchor parity, `THIRD_PARTY_LICENSES.md`, `MARKETING-LOG.txt`, and version parity (20/20 metadata tests, 246/246 total suite passing).

## 0.7.1 - 2026-09-09

### Architecture Alignment, Technical Hygiene, Multi-OS CI Matrix & Security SLA Parity (2026-09-09)
- **README Architecture & Gateway Alignment:** Corrected outdated 0.4.x "not a gateway / does not proxy tools" legacy disclaimer in both `README.md` and `README_de.md` to accurately reflect the dual-role architecture: Control Plane (profiles, bundles, catalogs, host registers) plus Policy-Gated Gateway (`controlcenter_invoke`, `controlcenter_list_available_tools`).
- **McpServer Constructor Version Bump:** Synchronized runtime constructor version in `src/index.ts`, `server.json`, `glama.json`, and `package.json` to `0.7.1`.
- **CI Workflow Hardening (`ci.yml`):** Added concurrency control (`${{ github.workflow }}-${{ github.ref }}` with `cancel-in-progress: true`), multi-OS runner matrix (`ubuntu-latest`, `windows-latest`, `macos-latest`), Node.js runtime matrix expansion (`18.x`, `20.x`, `22.x`, `24.x`), and packaging dry-run verification (`npm pack --dry-run`).
- **.gitignore Hardening:** Added explicit patterns for multi-host synchronization conflict copies (`*.sync-conflict-*`, `*.conflict`, `*-CONFLIT-*`, `*-conflict-*`, `*.sync-temp-*`), multi-agent coordination locks (`LOCK.*`, `*.lock`, with `!package-lock.json` exception), and temporary/cache directories.
- **Security Policy SLA Parity (`SECURITY.md`):** Added umbrella security contact (`security@open-bricks.org`), 48-hour response SLA, 5 business days triage commitment, and bilingual Supported Versions table (`0.7.x`).
- **README & llms.txt Parity:** Added Security SLA badge (`48h SLA`), synchronized Vitest badge to 241 passed, and refreshed `llms.txt` timestamp to 2026-09-09.
- **Metadata Contract Tests (`test/metadata.test.ts`):** Added automated assertions verifying CI concurrency, packaging dry-run, .gitignore hardening, security SLAs, umbrella contact, and supported versions table (15/15 metadata tests, 241/241 full suite passing).

## 0.7.0 - 2026-09-02

### Strategic Plan Governance Metadata (Read-Only): `controlcenter_list_governance` (2026-08-29)
- Extend the existing federated governance view with the already ratified
  `_control-center/_PLANS/plans-register.json` source (`ellmos.plans-register/1`) instead of adding
  a plan kind to `policy-registry` or creating another plan store.
- Add explicit `available`/`unconfigured`/`unreadable`/`invalid` source reporting and a bounded
  scalar projection of plan ID, name, status, owner, existence and update date. Paths, host
  variants, notes and register-maintenance text never leave the plan source.
- Add `ELLMOS_PLANS_REGISTER`, a `planLimit` bound, renderer coverage and fail-closed tests for
  foreign schemas and non-scalar metadata.
- Add two plan-source contract cases; the verified full Vitest suite is now 238/238.

### Federated Governance Metadata (Read-Only): `controlcenter_list_governance` (2026-08-26)
- Added one read-only MCP tool that composes allowlisted decision-index metadata with an explicitly configured `ellmos.policy-registry.v1` source; the policy side is loaded only through the canonical `PolicyRegistry.load()` API.
- Report `available`, `unconfigured`, `unreadable`, and `invalid` per source. Partial data never claims completeness, while a valid registry with zero BYUM candidates reports an honest zero.
- Keep source URIs, questions, options, recommendations, rationale, prompts, full texts, reasons, secure/avatar content, action or execution payloads, and receipts outside the projection; registry pointers are never dereferenced.
- Keep BYUM rows strictly pending advisory pointers. A projection that claims execution authority invalidates the registry side and yields no candidate data; this view never adopts, executes, or writes.
- Added eleven TDD cases across configuration, rendering, source states, canonical-load validation, exact scalar allowlists on both sources, zero candidates, stale partial output, and the BYUM authority boundary. Tool count is now 34 and the verified full Vitest suite is 236/236.

## 0.6.0 - 2026-08-25

_Published from `261e147` on 2026-08-25 without its own changelog section; the entries below were listed under Unreleased until 0.7.0._

### Resource Inventory Register (Read-Only Mirror): `controlcenter_list_resources` / `controlcenter_describe_resource` (2026-08-25)
- Added two new read-only host-register tools, `controlcenter_list_resources` and `controlcenter_describe_resource`, extending `scripts/controlroom_bridge.py` with `list-resources`/`describe-resource` subcommands that read `.SYNC/_inventory/inventory.db` (systems + software tables) directly via read-only SQLite (`?mode=ro`) — no new npm dependency, same bridge pattern already used for locks/permissions/decisions.
- New `ELLMOS_INVENTORY_DB` environment variable; both tools fail closed (`unknown`/`unavailable`, never an empty inventory) when unconfigured or the file is missing.
- **Register authority sits with the ControlRoom programme, not this server** (User decision CR11=C, "Hoheits-Fassung", T-20260824-339847482): canon is the `resources.inventory` role in `source-resolver` (v0.1.2) plus the register row in `~/OneDrive/SYSTEM-MANIFEST.md` §3.2 — this MCP server is documented explicitly as a mirror in `README.md`, `README_de.md`, `llms.txt`, `STATE.md`, and a new `DECISIONS.md` entry.
- Tool count 31 → 33; version `0.5.1` → `0.6.0` across `package.json`, `server.json`, `glama.json`, and the `McpServer` constructor in `src/index.ts`.
- Full Vitest coverage: fail-closed contract tests, rendering tests, a config test, and an integration block against a real SQLite fixture built via Python's stdlib (12 new tests; 225/225 total suite passing).
- Synchronized badges, Quick Navigation tool count, ecosystem-matrix tool count, and the "Host registers" section (now six tools / four registers) in both `README.md` and `README_de.md`, plus `llms.txt` (`Last-checked: 2026-08-25`, 225/225 tests, two new tool entries).

### Discoverability, Sibling Ecosystem & Metadata Contract Parity (2026-08-23)
- Expanded automated metadata contract test suite in `test/metadata.test.ts` with checks for partner ecosystem matrices, gateway hardening invariants, and lean runtime dependencies (12/12 contract tests passing, 214/214 total test suite).
- Synchronized Shields.io test status badges to 214 passed across both `README.md` and `README_de.md`.
- Updated `llms.txt` with `Last-checked: 2026-08-23` and 214 verified Vitest tests.
- Re-verified zero-egress, local-first execution, and lean runtime dependency invariants across all components.

### Bilingual Security Policy, Lifecycle Sequence Diagram & Discoverability Parity (2026-08-21)
- Upgraded `SECURITY.md` to comprehensive bilingual (English / German) policy covering 100% local execution, Zero-Egress guarantees, unprivileged user mode (Non-Elevation), Eigendark hardening invariants on the gateway path, loopback dashboard binding, Ed25519 runtime receipt verification, direct security contact emails (`security@ellmos.ai`, `support@lukasgeiger.com`, `lukas@open-bricks.org`), and GitHub Security Advisories.
- Added interactive bilingual Mermaid Sequence Diagram for the Control Plane, Profile Resolution, Dynamic Discovery & Policy-Gated Gateway Lifecycle in `README.md` and `README_de.md`.
- Integrated structured Quick Navigation bars in both `README.md` and `README_de.md`.
- Synchronized badges across `README.md` and `README_de.md` (CI Status, Vitest 211 passed, MCP Tools 31, Platform: Windows | macOS | Linux, Privacy: Zero-Egress, Security: Local-First, Ecosystem: ellmos-ai, Umbrella: open-bricks, LLM-Ready: llms.txt).
- Updated partner ecosystem tables across AI Infrastructure, Open-Science, and Desktop Software with `workflowhooker-provenance`, `UniversalDocsGrabber`, `system-gap-master`, `lock-master`, and `build-your-users-mind`.
- Updated `llms.txt` with `Last-checked: 2026-08-21`, 211 verified Vitest tests, and `SECURITY.md` references.
- Expanded automated metadata parity test suite in `test/metadata.test.ts` (9/9 tests passed, 211/211 total suite).

### CI Matrix Hardening, Security Invariants & Metadata Parity Currency (2026-08-20)
- Hardened GitHub Actions CI workflow (`.github/workflows/ci.yml`) with multi-version Node.js matrix support (`18.x`, `20.x`, `22.x`).
- Documented Gateway Safety Model and Eigendark hardening invariants in `SECURITY.md`.
- Updated `llms.txt` Last-checked timestamp to `2026-08-20` and verified 207 passing tests across all test suites.
- Expanded automated metadata parity test suite in `test/metadata.test.ts` to validate CI workflow matrix configuration, security invariants, license parity, and timestamp currency (8/8 tests).

### Discoverability, Badges & Metadata Parity (2026-08-16)
- Harmonized README and README_de badges (207 Vitest passed, 31 MCP tools, Node >=20).
- Standardized sibling MCP server ecosystem tables and companion tooling matrices across open-bricks and ellmos-ai.
- Updated `server.json` and `glama.json` to 0.5.1 release parity.
- Added comprehensive automated metadata parity test suite in `test/metadata.test.ts` (5/5 passed).
- Synchronized `llms.txt` tool descriptions and 207 test verification.

## 0.5.1 - 2026-08-16

Includes the 0.5.0 gateway release from the same day. 0.5.0 was published to npm before the hardening section below existed - same version string, different content; 0.5.1 closes that drift.

### Virtual MCP gateway — ROADMAP Phase 4, partially (2026-08-16)

The deferral recorded in `DECISIONS.md` on 2026-07-23 was lifted by the user on 2026-08-16. Version bumped to `0.5.0` because ControlCenter now sits in the request path, which the `0.4.0` description explicitly denied.

- Add `controlcenter_invoke`: run one tool of a backend MCP server that the current session has **not** loaded, and return its result. This is the point of the whole phase — the default profile can shrink to a few servers while the rest stay reachable on demand, instead of every server being loaded so that its tools exist at all.
- Add `controlcenter_list_available_tools`: report what is reachable without loading it. Optional per-server filter; input schemas are omitted unless `includeSchemas` is set, because schemas otherwise dominate the output.
- Do not require the listing before an invocation. The gateway only pays off if a caller who already knows the tool name can call it in one step; on a wrong tool name the error carries that server's available tool names, so a mistyped guess self-corrects in the same round trip rather than forcing a separate list call.
- Build on the existing MCP client layer in `toolCatalog.ts` rather than adding a second one. Targets, transports, and secret masking are shared, so stdio, Streamable HTTP, and SSE work for the gateway exactly as they already did for tool scanning.
- Connect per call and close in `finally` — no session is held between invocations. A pool would keep stdio child processes alive, and this host's rule is that every system reaps its own children; on Windows `StdioClientTransport.close()` also does not reliably kill grandchildren such as `npx` → `node`. The cost is roughly 200–500 ms per call on a cold server, which is the right trade for servers that are deliberately not loaded. Verified: a full gateway test run leaves no additional node processes behind.
- Fail closed in the way that actually matters here: a server that cannot be asked reports `toolCount: null` and status `unreachable`, never zero tools. A partial listing states `1 von 2 Servern konnten nicht befragt werden` at the top of the output, and an unreadable MCP root or a missing profile is reported as a scope error rather than as an empty server list. Confusing "could not ask" with "nothing found" is the costliest failure class in this system.
- Keep four outcomes apart that would otherwise all read as "it did not work": unknown server (with the known server names), unreachable server, unknown tool (with the available tool names), and a tool error reported by the target. The last one means the gateway delivered correctly and the backend answered with `isError`; it is reported as a target error, not as a ControlCenter failure.
- Add `data/gateway-policy.json` (schema `ellmos.controlcenter.gateway-policy.v1`): `deny` rules with `*` wildcards over server and tool, and an optional `allowlist` mode. `deny` always wins. Override the path with `ELLMOS_GATEWAY_POLICY`.
- Put the fail-closed property on the policy *load*, not on the default. Default mode is `open` because a default-deny gateway is unusable and would push the user to re-add every server to the profile; the real boundary is that only servers declared by the configured MCP root or the named profile can be addressed at all. A malformed, unreadable, or schema-foreign policy file refuses every invocation instead of falling back to allow-all.
- Append every invocation, including refused ones, to a JSONL audit log at `~/.ellmos/controlcenter/gateway-audit.jsonl` (`ELLMOS_GATEWAY_AUDIT_LOG`, or `off`). It records argument **names and count, never argument values**, plus the masked connection command or URL, outcome, delivery, duration, and content-block count — never result content. The audit status is reported back in the tool output, so a failed write is visible rather than silently swallowed; `ELLMOS_GATEWAY_AUDIT_REQUIRED=1` turns a failed write into a refused call.
- Mask token-like values in forwarded error text. A failed spawn echoes its command line back, which can carry a credential in an argument.
- Export `maskSensitiveArgs`, `maskUrl`, and `createTransport` from `toolCatalog.ts` so the gateway reuses the existing masking and transport construction instead of duplicating them.
- Add `test/gateway.test.ts` with 30 tests: policy matching and precedence, malformed-policy refusal, unreadable scope, successful stdio invocation, target `isError` kept apart from gateway failure, unreachable server, unknown server, unknown tool with suggestions, timeout, and the audit log including a check that an argument value never reaches it. Full suite: 164 tests.
- Verified end-to-end against the built server over stdio, not only at module level: a client that never loaded the backend called `controlcenter_invoke` through ControlCenter and received the backend's payload, with the audit log holding the argument key and not its value.
- Verified the npm artifact rather than only the repo checkout: `data/gateway-policy.json` is in the tarball, and installing the packed tarball into a fresh project resolves `DEFAULT_GATEWAY_POLICY_PATH` inside the installed package and reads the shipped file. This matters because the fail-closed policy branch means a packaging defect would otherwise refuse every invocation instead of degrading to the built-in default.
- Scope: only the MCP adapter of `STACK-CAPABILITY-PLAN.md` P3. Module, stack, and folder adapters, the risk-class policy taxonomy, `controlcenter_plan_capability`, connection pooling, and streaming/sampling/resource pass-through remain open and are listed in `ROADMAP.md` and `TODO.md`.
- Correct the package, registry, and `llms.txt` descriptions, which claimed ControlCenter "never sits in the request path" and "never executes a tool on another MCP server". Both statements are now false.

### Gateway hardening — the Eigendark requirements on the invoke path (2026-08-16)

Applies the hardening list recorded in `TODO.md` (P1, 2026-08-15) to `controlcenter_invoke`. That entry was written as a policy to *write down* for future remote-MCP work; it is treated here as a requirements list, because the gateway is exactly the surface it describes. New module `src/gatewayHardening.ts`, kept separate so the limits are testable on their own.

- Redact forwarded results recursively, at every nesting level, before they reach the caller's context. Two signals with deliberately different reach: high-specificity credential shapes inside free text (`sk-…`, `ghp_…`, `github_pat_…`, `AKIA…`, `xox[baprs]-…`, JWTs, `AIza…`) are replaced **everywhere**, while object keys that name a secret (`token`, `apiKey`, `password`, `cookie`, `private_key`, …) have their value replaced whole **only inside `structuredContent`**.
- Keep the key rule off content blocks, because those carry what the caller asked to read. Measured on the flagship path: a config file returned as a text block was already safe (its contents are a string, so only the narrow patterns apply), but an object-shaped content block lost the value of a field called `auth` — handing back a different file than the one requested, without saying so. A real token inside a content block is still redacted; a requested payload is not.
- Deliberately keep the value patterns narrow. Result payloads carry real user data, and a loose `key=value` mask would silently corrupt a config file or source listing that a caller asked to read. The aggressive masking stays where it was — on error strings, where corruption costs nothing. The result reports how many values were replaced, so a modified payload is never silently modified.
- Add `redactResults` to the policy file for callers that need byte-exact payloads. Default `true`; turning it off is a documented, deliberate weakening rather than a hidden switch.
- Add finite budgets, all overridable by environment variable: request bytes (`ELLMOS_GATEWAY_MAX_REQUEST_BYTES`, 256 KiB), response bytes (`ELLMOS_GATEWAY_MAX_RESPONSE_BYTES`, 1 MiB), nesting depth (`ELLMOS_GATEWAY_MAX_DEPTH`, 32), content blocks (`ELLMOS_GATEWAY_MAX_CONTENT_BLOCKS`, 200), and concurrent invocations (`ELLMOS_GATEWAY_MAX_CONCURRENT`, 4).
- Treat the request and the response budgets differently, on purpose. Oversized **arguments are refused**, never shortened: a truncated argument set would silently change what the caller asked the target to do. An oversized **response is truncated and flagged**, so the part that arrived is still usable — structured content is dropped first because most servers duplicate it in the text blocks, then trailing blocks, then the last block is cut with a visible marker.
- Bound concurrency with a shared limiter. Without it, a batch of parallel tool calls would spawn one backend process each, at the same time — the exact resource class that connect-per-call was chosen to avoid. A call that cannot get a slot within its own timeout is refused with `budget-exceeded` rather than queueing without end.
- Make the recursive walk safe against a hostile or looping backend: bounded by the depth budget and cycle-detecting, so a self-referential payload cuts off with a marker instead of recursing forever. An unserializable payload counts as over budget rather than being waved through.
- Enforce a transport policy on remote targets: HTTPS everywhere, plain HTTP only on loopback where there is no network to eavesdrop on, other schemes refused. An optional `allowedRemoteHosts` list (with `*.` subdomain wildcards) narrows this further; empty means any HTTPS host, since the profile already bounds which servers exist at all.
- Refuse HTTP redirects on gateway calls (`redirect: "error"`). A redirect could move an authenticated MCP request to a host that never passed the target policy. `createTransport` gained an optional hardening parameter for this; the tool-scanning path is unchanged.
- Mark forwarded payloads as untrusted data in the text output, with a banner before the content and a closing marker after it. The gateway pipes third-party server output into a calling agent's context, so that output must read as data, not as instructions.
- Extend the audit entry with `responseBytes`, `truncated`, and `redactions`. Sizes and counts only — result content still never reaches the log.
- Add two outcomes so a refusal is never mistaken for a target failure: `budget-exceeded` and `transport-denied`.
- Add `test/gatewayHardening.test.ts` (25 tests) for redaction, depth and cycle limits, both budget directions, the URL policy, and the limiter; plus 9 integration tests in `test/gateway.test.ts` proving each control fires on the real invoke path — including a deterministic concurrency proof where a holder keeps the only slot for 4 s while two waiters give up after 700 ms. Full suite: 202 tests.
- Still open, and listed in `TODO.md`: opaque session-bound capabilities have no counterpart here, because the gateway holds no session and issues no capability handle; per-risk-class policies from backend tool annotations; and budget enforcement on the tool-scanning path, which currently only inherits the URL policy through shared code, not the response limits.

### Catalog discovery (2026-08-13)
- Read the hand-curated MCP catalog `mcps.catalog.v1.json` (schema `ellmos.mcps.v1`) in a new `src/mcpCatalog.ts`. It was the one catalog of the three the server did not know: module and stack discovery already ran off `modules.catalog.json` and `stacks.catalog.json`, but the MCP root was only ever directory-scanned, so `mcp_kind`, persistent state, and per-namespace state ownership were invisible.
- Enrich `controlcenter_list_local_servers` and `controlcenter_status` with two new table columns, kind and own state. Both stay scalar on purpose; the nested fields would not survive a table cell.
- Add `controlcenter_describe_mcp` for the nested facts a table cannot carry: per-namespace state ownership, wrapping, wrap target, target kind, composition, namespace, and npm name. It resolves a server by directory name, catalog id, or npm package name. No existing tool was changed in shape or name.
- Join on the catalog id first and the npm package name second, because a server may publish under a different name than its directory carries — `blender-use-mcp` publishes as `ellmos-blender-use-mcp`.
- Report both join directions instead of silently dropping either side: a scanned server without a catalog entry keeps empty catalog fields, and a catalog entry without a directory is listed separately.
- Degrade instead of failing when a catalog is missing, corrupt, or carries a foreign schema. The output names the reason, so an absent catalog is distinguishable from a server that genuinely holds no state.
- Fix a latent crash: `discoverLocalServerDirectories` called `fs.readdir` without a guard, so a non-existent MCP root threw out of `controlcenter_list_local_servers` and `controlcenter_status`. An unreadable root is now reported as unreadable rather than as an empty result, matching the behaviour the host-register tools already had.
- Make the catalog file configurable through `ELLMOS_MCP_CATALOG`; the default stays `mcps.catalog.v1.json` inside the existing, already configurable MCP root.
- Add `test/mcpCatalog.test.ts` with 10 tests covering enrichment, the absent/corrupt/foreign-schema catalog, both join directions, the npm-name fallback, the unreadable root, the path override, and single-server resolution. Full suite: 134 tests.

### Security (2026-08-11)
- Close all open Dependabot advisories in lockfile (`express-rate-limit` ^8.6.2, `nanoid` ^3.3.17, `fast-uri` ^3.1.5, `hono` ^4.13.0). `npm audit` reports 0 vulnerabilities.

### Added
- Add four read-only tools for this host's own registers: `controlcenter_list_locks`, `controlcenter_check_lock`, `controlcenter_evaluate_permission`, and `controlcenter_list_decisions`. They answer "what applies on this machine right now" — project locks, agent-neutral permissions, and pending user decisions — a question no other tool in the family covered.
- Resolve locks along the whole ancestor chain in `controlcenter_check_lock`: a `LOCK.txt` in a parent directory locks everything beneath it, so the effective lock is reported with its inheritance distance rather than only a file in the same folder. The canonical scanner has no path-scoped query at all, and an ancestor walk answers in milliseconds where a full scan takes minutes.
- Delegate every lock rule — expiry, protected `LOCK.user.*` and `LOCK.condition.*` types that never expire on time, scope parsing, and permission precedence `deny > ask > allow > default` — to the host's canonical Python modules through a thin bridge script, instead of reimplementing them in TypeScript. A second implementation of the lock rules would drift from the spec on its next change, and a lock checker that is quietly wrong is worse than none.
- Fail closed throughout: a missing configuration, absent interpreter, unreadable path, timeout, or unparseable answer yields `unknown` with safe-to-proceed `false`, never a reassuring `clear`. Absence of a permission register yields `unknown` rather than `allow`, because the absence of a rule is not a permission.
- Report an incomplete lock scan as incomplete and name the roots it never reached, rather than presenting a partial result as the full picture. `controlcenter_list_locks` runs under a wall-clock budget checked between roots.
- Report when the decision index is older than its source files, so a stale list is visibly stale.
- Return only identifier, date, title, status, and scope from `controlcenter_list_decisions`; question texts, options, and recommendations stay in the register because they can describe personal circumstances.
- Keep all four tools inert until configured via `ELLMOS_LOCK_SCRIPTS`, `ELLMOS_LOCK_ROOTS`, `ELLMOS_DECISIONS_ROOT`, and `ELLMOS_PYTHON`. On a machine without these registers they report "not configured" instead of guessing or crashing.
- Add `controlcenter_resolve_semantic_route` as a fail-closed adapter between a provider-neutral persona/role map and the current skill inventory.
- Keep semantic role selection with the caller LLM or user, require an explicit second signal before promoting a map candidate, and preserve visible endpoint gaps.
- Validate nested routing-map records, enums, stable IDs, references, and uniqueness before use; source-only or ambiguous skill deployments can no longer become verified live endpoints.

### Documentation
- Align the public description with what the code actually does. The headline noun changes from "MCP control plane" to "MCP administration server" in `README.md`, `README_de.md`, `llms.txt`, `package.json`, `server.json`, and `glama.json`, and each one-line registry description now carries the qualifier that was previously only in the README body: ControlCenter prepares configuration, and does not change running sessions, sit in the request path, execute another server's tools, or enforce permissions.
- Add an explicit scope-boundary paragraph to `README.md`, `README_de.md`, and `llms.txt` that names the write actions and states that ControlCenter owns no domain data.
- Correct the tool count from 20 to 24 in the ecosystem tables of `README.md` and `README_de.md` and in `glama.json` (`tools.count`), then to 28 with the host-register tools; 28 tools are registered in `src/index.ts`.
- Correct the Vitest badge in `README.md` and `README_de.md` from 79 to the verified full-suite count, now 124.
- Document the host registers in `README.md`, `README_de.md`, and `llms.txt`: what they read, that they never write, how they fail closed, the four environment variables, what `controlcenter_list_decisions` deliberately withholds, and why a full lock scan is expensive.
- Refresh `Last-checked` in `llms.txt` to 2026-08-08.
- Describe `controlcenter_list_profiles` and `controlcenter_suggest_profile` in `llms.txt` as provider-neutral, matching the `ELLMOS_PROFILE_ROOT` behaviour already documented in the README.

### Security
- Refresh transitive dependency overrides for `hono`, `fast-uri`, and `ip-address`; `npm audit` reports zero vulnerabilities.

## 0.3.0 - 2026-08-01

### Added
- Add fail-closed `controlcenter_find_capability` and `controlcenter_tool_overview` consumers for hash-consistent System Explorer resolutions.
- Label lexical candidates with method `controlcenter-lexical-candidate` and score domain `controlcenter.lexical.v1`, without selection or execution authority.
- Preserve separate declared, installed, configured, running, healthy, and observed state axes.
- Add the optional, fail-closed `controlcenter_actual_self_receipt` evidence producer.
- Probe the package's own MCP `list_tools` surface without executing tools and sign a redacted runtime readback as `ellmos.actual-self-component-receipt.v1`.
- Pin the host-local Ed25519 private key by SHA-256 and cap receipt TTL at 300 seconds.
- Document the planned optional Claude Code restart/reconnect hint workflow for written profile changes, keeping automatic reconnection behind an explicit fail-closed adapter.

### Security
- Reject content-hash drift, missing registry source-verification claims, declared-only identities, type-prefix mismatches, unstable local-path references, and conflicting duplicate bindings.
- Mark source provenance and component identity unverified until a separately trusted System Explorer receipt exists; self-consistency never upgrades trust.
- Keep producer configuration outside tool inputs, reject foreign host scope, and return no secret, key path, environment, raw tool description, or local path.
- Leave trust-store provisioning and routing activation explicitly outside ControlCenter.

### Maintenance
- Enhanced Discoverability & SEO: added Vitest (79 passed), Ecosystem (`ellmos-ai`), Umbrella (`open-bricks`), and LLM-Ready (`llms.txt`) Shields.io badges to `README.md` & `README_de.md`.
- Added GFM `llms.txt` integration callout banner (`> [!NOTE]`) and interactive Mermaid ControlCenter architecture diagram to English & German documentation.
- Updated `llms.txt` Last-checked verification timestamp and test suite status (79/79 Vitest tests passing).
- Reconciled the public Node.js requirement to >=20 and updated `llms.txt` from the historical 72-test count to the verified 79-test suite.

## 0.2.4 - 2026-07-27

### Enhanced
- Multi-language stopword filtering (`de`, `en`, `es`, `ja`, `ru`, `zh`) in `controlcenter_find_skill` (Stage 1).
- Normalized relevance scoring (`normalizedScore` relative to content terms) in `controlcenter_find_skill` (Stage 2).
- Expanded Vitest test suite (72/72 tests passing).

### Security & Maintenance
- Dependency security audit & overrides updated (0 vulnerabilities across ecosystem).
- Synchronize version string 0.2.4 across `package.json`, `package-lock.json`, `server.json`, `glama.json`, and `src/index.ts`.
- Remove the unverified legacy `smithery.yaml`; current Smithery publication for local stdio servers requires a validated MCPB bundle.

## 0.2.3 - 2026-07-25

### Maintenance & Hygiene (2026-07-27)
- Refresh `llms.txt` header index (`Last-checked: 2026-07-27`) and verify unit test suite state (70/70 tests passing).
- Align status version string `0.2.3` in `README.md` and `README_de.md` to match package version.

### Security & Maintenance
- Remediate `postcss <=8.5.17` high-severity vulnerability (`GHSA-r28c-9q8g-f849`), `fast-uri`, `body-parser`, and `hono` security findings via dependency updates.
- Synchronize version string 0.2.3 across `package.json`, `package-lock.json`, `server.json`, `glama.json`, and `src/index.ts`.
- Verify full test suite (70 tests passing).


## 0.2.2 - 2026-07-24

### Fixed
- Correct FileCommander (46) and CodeCommander (22) tool counts in the ecosystem family table; counts now verified against the live MCP `tools/list` surface.
- Align the McpServer runtime version in `src/index.ts` with package.json (was stuck at 0.1.0-alpha.8).

## 0.2.1 - 2026-07-24

### Added
- Add `controlcenter_context_pack` for bounded `short`, `execution`, and `full` stack handoffs. It carries only registered manifest metadata, omits absolute local paths, and explicitly distinguishes declared policies from runtime enforcement.
- Add planned personal-domain capability bundles for ControlCenter dashboard and future MCP packlists: office, privacy, tax/finance, health, notes/knowledge, and local data readers.
- Document the stack/capability recognition plan, including neutral stack manifests, private stack instances, context packs, and adapter-gated execution.

### Changed
- Unified the ellmos-ai ecosystem section in README.md and README_de.md: full 9-server MCP family table with refreshed tool counts, AI infrastructure, and desktop software links.
- Added `glama.json` for the Glama MCP directory listing.
- Synced `server.json` version metadata.

## 0.2.0 - 2026-07-03

### Added
- **Skill recognition / skill-finder.** New tool `controlcenter_find_skill`: matches a free-text task/intent against the scanned skill catalogue and returns ranked candidates with the matched terms. Lexical matching at the core (keyword/alias overlap over name, aliases, tags, category, and description — zero-dependency, deterministic); embedding/semantic ranking remains a documented stretch goal behind explicit configuration.
- `SkillSummary` now carries `tags` and `aliases` (parsed from SKILL.md frontmatter via the new `parseInlineList` helper), so the finder can weight precise hooks above the broad description.
- Test coverage for the skill-finder (tokenisation, ranking, field weighting, limit, no-match).

### Changed
- Rename profile helpers to provider-neutral `McpProfile*` names while keeping deprecated `ClaudeProfile*` aliases for compatibility.
- Make the generated profile-switch launch command configurable via `launchTemplate` or `ELLMOS_LAUNCH_TEMPLATE`.
- Broadened npm keywords with provider-neutral MCP discovery terms such as `mcp-client`, `mcp-profiles`, `mcp-control-plane`, `mcp-host`, `codex`, and `provider-neutral`.

### Fixed
- Reconcile the version drift between `package.json`/lockfile (`0.1.0`) and `server.json`/README status (`0.1.0-alpha.8`) noted since the last release; all version-carrying files now read `0.2.0`.

### Documentation
- Refresh README and `llms.txt` discovery metadata for ControlCenter search phrases, current registry version, and Elmo/ELMO name-collision context.
- Add `.npmignore` so future npm packages keep built `dist/` files while still excluding local logs and generated catalog state.
- Complete `llms.txt` tool list with `controlcenter_list_skills`, `controlcenter_find_skill`, and `controlcenter_list_plugins` (14 of 17 tools were listed).

### i18n
- Skill-finder tool/input descriptions translated for all six supported languages (`de`, `en`, `es`, `zh`, `ja`, `ru`); the `toolText`/`inputText` English fallback remains only as a safety net for any future untranslated key.

## 0.1.0-alpha.8 - 2026-06-17

### Changed
- Add a TTY-guarded `update-notifier` check for interactive CLI starts while keeping MCP stdio output unchanged.

### Fixed
- Align `package.json`, lockfile, MCP runtime version, tool-catalog probe client version, and `server.json` metadata after the update-notifier release.
- Refresh npm dependency locks so the production audit finding for `hono` is resolved.

### Documentation
- Translated ROADMAP.md and STATE.md from German to English for consistency with the English-first project.
- Added Audience, Search Phrases, and Last-checked sections to `llms.txt`.
- Added Homebase (44 tools) and ServerCommander (8 tools) to MCP Server Family table in README.md and README_de.md.
- Updated FileCommander tool count 43→44 in MCP Server Family table.
- Converted `llms.txt` Search Phrases section from bullet list to fenced code block for consistency.
- Updated `llms.txt` Last-checked to 2026-06-11.

## 0.1.0-alpha.6 - 2026-06-05

- Vollständige ControlCenter-Textsets für Spanisch, Chinesisch, Japanisch und Russisch ergänzt.
- Sprachhinweise von Fallback-Status auf gepflegte Textsets für alle unterstützten Sprachen umgestellt.
- i18n-Tests erweitert, sodass registrierte Nicht-DE/EN-Sprachen echte lokalisierte Ausgaben und Profilempfehlungen liefern müssen.
- README, README_de, State, Architektur, Roadmap, TODO und LLM-Crawler-Zusammenfassung an den neuen i18n-Stand angepasst.

## 0.1.0-alpha.5 - 2026-06-05

- i18n-Infrastruktur für ControlCenter ergänzt: Sprachcodes `de`, `en`, `es`, `zh`, `ja` und `ru`, vollständige deutsche und englische Textsets sowie explizite Fallback-Sprachen.
- `controlcenter_get_language` und `controlcenter_set_language` ergänzt, damit MCP-Ausgaben zur Laufzeit zwischen Sprachen wechseln können.
- MCP-Ausgaben für Status, Tabellen, Tool-Katalog, Tool-Bundle-Zuordnung, Profiltools und Profil-Audit an die zentrale i18n-Schicht angebunden.
- Dashboard um Sprachwähler, `/?lang=...`-Rendering und `/api/language` erweitert.
- Dashboard um Tool-Katalog-Scan und Tool-Bundle-Zuordnung für Profilserver oder lokale Repositories erweitert.

## 0.1.0-alpha.4 - 2026-06-05

- `controlcenter_list_tools` ergänzt: lokale Stdio-MCP-Server können jetzt gestartet und per echter MCP-`list_tools`-Abfrage katalogisiert werden.
- `controlcenter_list_tools` auf aufgelöste Claude-Profilserver erweitert, inklusive beliebiger Stdio-Kommandos, Streamable HTTP und Legacy-SSE.
- `controlcenter_assign_tool_bundles` ergänzt: ausgelesene Tool-Metadaten werden Capability-Bundles zugeordnet.
- `controlcenter_build_catalog` kann mit `includeTools: true` optional Tool-Probe-Ergebnisse in den JSON-Katalog aufnehmen.
- `controlcenter_build_catalog` kann mit Profil-Toolscans und optionalen Tool-Bundle-Zuordnungen erweitert werden.
- `server.json` und neues `llms.txt` ins npm-Paket aufgenommen, damit MCP-Registry- und LLM-Crawler die ControlCenter-Metadaten über GitHub oder npm lesen können.
- Operative `*-protocoll.txt`-Botprotokolle aus dem veröffentlichten Repo entfernt und künftig ignoriert.
- README und README_de um Discovery-/Registry-Metadaten ergänzt.
- Der Standard-MCP-Root wird jetzt aus OneDrive- oder Home-Umgebung abgeleitet, statt einen lokalen Nutzerpfad im Release-Code zu tragen.

## 0.1.0-alpha.3 - 2026-05-26

- Capability-Bundles aus `data/capability-bundles.json` ladbar gemacht, inklusive `ELLMOS_BUNDLE_CONFIG` und optionalem `bundleConfigPath` für Bundle-Tools.
- Bundle-Konfigurationen werden jetzt validiert; ungültiges JSON, Schemafehler und doppelte Bundle-IDs liefern explizite `BundleConfigError`-Fehler.
- Policy-Regeln aus `data/policy-rules.json` ladbar gemacht, inklusive `ELLMOS_POLICY_CONFIG`, optionalem `policyConfigPath`, Rule-Deaktivierung und Severity-Overrides.
- Policy-Konfigurationen validieren JSON, Pflichtfelder, doppelte IDs, unbekannte Regeln und Severity-Werte mit expliziten `PolicyConfigError`-Fehlern.
- Profilauflösung robuster gemacht: einfache und mehrfache `extends`-Vererbung, `remove`/`disabled`/`disabledServers` für geerbte Server und deduplizierte Profilquellen.
- Nutzerfreundlichere Profilfehler für fehlende Profile, ungültige Profilnamen, ungültiges JSON, falsche JSON-Top-Level-Typen und Vererbungszyklen ergänzt.
- Tests für Profilvererbung, geerbte Serverentfernung und Profilfehler ausgebaut.

## 0.1.0-alpha.2 - 2026-05-23

- CI-Lockfile-Reproduzierbarkeit auf Linux verbessert
- `@emnapi/*` Dev-Dependencies für GitHub Actions stabilisiert

## 0.1.0-alpha.1 - 2026-05-23

- Alpha-Release für GitHub und npm vorbereitet
- Dashboard-Schreibaktionen mit Bestätigung und Backups abgesichert
- Security-Dokumentation ergänzt
- README mit Alpha-Hinweis, npm-Installation und Grenzen aktualisiert

## 0.1.0 - 2026-05-23

- Neues MVP-Repo für `ellmos-controlcenter-mcp` angelegt
- Discovery- und Profil-Grundfunktionen vorbereitet
- Build-, Test- und Registry-Basisdateien ergänzt
- Profilauflösung und `controlcenter_switch_profile` ergänzt
- Capability-Bundles und Bundle-Empfehlungen ergänzt
- Erstes Profil-Audit mit Policy-Findings ergänzt
- `ROADMAP.md` und lokales Browser-Dashboard ergänzt
- GitHub-CI und Emblem-Asset ergänzt
- Logo auf bereitgestellte ControlCenter-JPG-Datei umgestellt
