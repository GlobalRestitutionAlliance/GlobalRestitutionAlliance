# CUBA BASELINE STANDARD — Permanent Binding Standard for ALL GRA Repositories

**Status:** PERMANENT (user directive, 2026-12-28). Binding on **every session, LLM, agent,
and model** working in **every repository** of this workspace (800+ repos and all future repos).
**Canonical exemplar:** `LATIN_AMERICA/US_CU_CUBA` → `GlobalRestitutionAlliance/latam-us-cu-cuba-master-litigation`.
**Amendment:** only by direct user directive (see `AGENTS.md` authority protocol). Agents may
not relax, reinterpret, or waive any provision of this standard.

---

## 1. Scope & Force

This standard makes the Cuba repository's structure, pipeline, workflow, templates, and
strategies the **permanent floor** for every campaign repository in the workspace:

- Every existing repo (800+) is measured against it; drift is remediated in batches, never by lowering the standard.
- Every new repo is built from it (see `.opencode/build_candidate_repos.py`, the region-agnostic builder).
- Every session/agent/model inherits it via `AGENTS.md` (workspace instructions) and the
  `WORKFLOW_REPLICATION_PLAYBOOK.md` (operational phases).

## 2. Canonical Repository Structure (non-negotiable skeleton)

```
<repo-root>/
├── .antigravity/{agents,datasets,knowledge/vector-index,rules,skills,templates,tools,workflows}
├── .github/{CODEOWNERS, ISSUE_TEMPLATE/, PULL_REQUEST_TEMPLATE.md,
│            workflows/integrity-verification.yml, workflows/mirror-sync.yml}
├── 00_Master_Knowledge_Base/     # crosswalks, dashboards, dossiers, timeline, actor matrix,
│                                 # RESEARCH_PROTOCOL.md, source registries
├── 01_Pleadings_and_Complaints/
├── 02_Discovery_and_Evidentiary/
├── 03_Evidentiary_Exhibits/      # PRIMARY_PUBLIC_SOURCES.csv, EVIDENCE_INTAKE_LOG.md, Immutable_Ledger/
├── 03_Motions_and_Briefs/
├── 04_International_Tribunals/
├── 05_Strategic_Doctrines_and_Red_Team/
├── 06_Trial_and_Appellate_Prep/
├── 07_Enforcement_and_Restitution/
├── 99_Archives_and_Manifests/    # LEGAL_ACCURACY_REVIEW_CHECKLIST.md, backups, filing index
├── VERIFICATION_KEYS/sha256_manifest.txt
├── README.md  MANIFESTO.md  GOVERNANCE.md  CONTRIBUTING.md  SECURITY.md  LICENSE.md
├── Master_Armory_Manifest.md  Expansion_and_Audit_Log.md  Master_Chain_of_Custody_Log.md
└── .gitignore  .gitattributes   # strict LF; binaries declared
```

Root-doc suite and CI templates are reproduced from the Cuba baseline by the region-agnostic
builder (`.opencode/build_candidate_repos.py`), with documented adaptations for new campaigns:
generic copyright year/parties in LICENSE (Cuba's 1805–2026 line is campaign-specific),
`Track: curr` registry token, "planned remote" hedging until GitHub creation is authorized,
and a manual-dispatch-only mirror workflow per §8. No repo may omit or rename a canonical path.

## 3. Naming Contract

Governed by `ops-meta-repo-registry` Naming Contract v2
(`[<track>-]<continent>-<offending-nation ISO2>-<victim-location (self-identified)>-master-litigation`,
lowercase kebab-case, `master-litigation` terminal token, master repos carry no event segment).
Per-offender pattern (West Papua precedent) for multi-state nations. The registry
(`ops-meta-repo-registry/registry/repos.json`) is the single source of truth; every new repo
is registered there and in root `repos.json` **upon GitHub creation** — which itself requires
the TRIPLE AUTHORIZATION protocol (§8). Local scaffolds that do not yet exist on GitHub are
NEVER pre-registered in the inventory.

## 4. Evidentiary Doctrine (hard rules — no exceptions)

1. **No fabrication.** Never invent citations, docket numbers, archival IDs, quotes, dollar
   amounts, vector counts, agent/skill counts, or authenticated-evidence claims. Metrics in
   READMEs/manifests must reflect real artifacts only.
2. **Hash everything.** Every artifact gets SHA-256 (FIPS 180-4); `VERIFICATION_KEYS/sha256_manifest.txt`
   refreshed after every content change; captures carry sidecar metadata (URL, final URL, status,
   content-type, bytes, captured_at, custodian, headers).
3. **Status discipline.** Web captures default to `PUBLIC_CAPTURE_UNAUTHENTICATED`; scaffolds to
   `SCAFFOLD`; uncited claims to `PENDING_PRIMARY_SOURCE`; user-supplied current events to
   `USER_REPORTED_PENDING_VERIFICATION`. Nothing is `VERIFIED`/`AUTHENTICATED` without a local
   hashed artifact **and** human/counsel sign-off.
4. **Backup before overwrite** (`99_Archives_and_Manifests/pre_bolster_backup/`).
5. **Honest gaps.** Missing records become explicit research leads / failed-capture worklists —
   never papered over.
6. **Formal register.** Pleadings, briefs, dashboards, dossiers use strictly formal legal
   phrasing; rhetorical or extra-legal strategic terminology is prohibited in formal instruments.

## 5. Research Thoroughness Doctrine (binding; Cuba exemplar)

**Exemplar: the Kennedy–Lansky–Onassis vector cluster** in the Cuba repo
(`00_Master_Knowledge_Base/Master_Chronological_Vector_Timeline.{md,csv}` +
`Master_Actor_Node_Matrix.{yaml,_Dashboard.md}`; vectors 1806–1813 and linked nodes):
a single actor cluster traced across eras — 1932 consortium, 1948 strategic relationships,
1950 financial-network nexus, 1957 monopoly decrees, 1963/1968 assassination-evidence
frameworks, family-political correlations — each event year-placed, era-tagged, categorized,
date-ranged, and bidirectionally cross-linked to every related vector, with per-entity
occurrence counts, temporal spans, and match tiers.

Every repo must apply:
1. **Full-continuum sweep** — treat the entire historical continuum (200+ years where the record
   supports it) as ONE evidentiary field: antecedents, event window, aftermath, modern successors.
2. **Sequential AND correlating events** — master chronology (year-ordered) plus correlation graph
   (cross-era connections). Every located event is *potential* evidence until affirmatively excluded
   **with logged rationale**; silence is not exclusion.
3. **Multi-era actor wiring** — trace each cluster across every era it touches; bidirectional
   `linked_vectors` to all related nodes.
4. **Actor-node completeness** — every implicated individual/institution/agency/corporation/bank/
   government/intermediary/successor; roles and interests; follow-the-money (origins, flows,
   instruments, holdings, custody); motive & quid-pro-quo; explicit beneficiary analysis.
   (Identical to the Vector/Node Construction Doctrine in `AGENTS.md` §6 — they are one doctrine.)
5. **Source-family diversity** — corroborate across government archives, declassified records,
   judicial dockets, press archives, parliamentary records, UN/NGO documentation, oral histories.
   Single-family claims stay `PENDING` until corroborated or hashed.
6. **Timeline regeneration** — after any corpus change, regenerate timeline + actor matrix so no
   node falls out of scope; the traceable node set must increase, never decrease.
7. **Required artifacts per repo** (Phases D+): `Master_Chronological_Vector_Timeline.{md,csv}`,
   `Master_Actor_Node_Matrix.{yaml,md}`, `RESEARCH_PROTOCOL.md`, intake log + immutable ledger.

## 6. Pipeline (Phases A–I, per WORKFLOW_REPLICATION_PLAYBOOK.md)

A structural baseline → B README/manifest uplift → C deep scaffold → D `.antigravity` depth →
E filing-grade scaffolds & review gates → F evidence harvest (provenance sidecars) →
G citation population (review-gated) → H legal validation (human/counsel required) →
I filing packages & CI. New repos are built with the region-agnostic builder
(`.opencode/build_candidate_repos.py`) and tracked in `.opencode/TASK_LEDGER.md` batches.

## 7. Verification Gates (mandatory before any conclusion)

- Structure check (all canonical dirs/files present) + SHA-256 manifest parity = 0 drift.
- Lint/typecheck/tests where applicable; adversarial review gate for multi-file changes.
- Phase H counsel sign-off before any filing-ready or externally-legally-reliable claim.
- Post-expansion audit gate: field gaps, hash mismatches, duplicate IDs, schema uniformity.

## 8. Governance, Accounts & Hygiene

- GRA repos pushed **only** with `GlobalRestitutionAlliance` credentials; never mix accounts;
  never embed tokens in remote URLs; never commit the credentials registry.
- Public-repo creation/visibility changes require the TRIPLE AUTHORIZATION protocol
  (3 separate direct user confirmations) per `AGENTS.md`.
- **Third-party mirroring gate:** pushing repo history to non-GitHub hosts (GitLab, Codeberg,
  IPFS, etc.) requires an explicit owner decision recorded in `.opencode/TASK_LEDGER.md` before
  any mirror workflow is enabled. Scaffolded `mirror-sync.yml` files are manual-dispatch-only,
  never auto-triggered, never force-push, and never swallow failures. The reversion protocol's
  "synchronize across mirrors" step applies only to mirrors actually authorized under this gate.
- Default branch `main`; strict LF.

---

*This standard is permanent. It applies identically to the Cuba exemplar itself, the 800+
existing repos, and every future repository. Where an existing repo has not yet been uplifted
to this standard, that is remediation debt to be repaid in tracked batches — the standard does
not bend to the debt.*