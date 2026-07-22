# Ewing-Trial-Finder — TASKS.md

> Status: Draft · Version: 0.1.0 · Last updated: 2026-06-28 · Owner: TBD (maintainer) · Lane: donated

Backlog for **Ewing-Trial-Finder** (slug: `ewing-trial-finder`), a plain-language, openly-licensed
finder of **Ewing sarcoma and pediatric/AYA-sarcoma clinical trials** from **ClinicalTrials.gov** for
families and patients. It surfaces and explains trials in plain words with **provenance on every
assertion** — and it **never gives medical advice, determines eligibility, ranks trials, or states
prognosis.** See `PLAN.md` for full context.

> **CANCER GUARDRAILS (binding):** open-access / aggregate / de-identified data **only**
> (ClinicalTrials.gov public registry is in scope; **controlled-access — dbGaP, EGA, individual-level
> biobanks — and ANY identifiable patient data are OUT OF SCOPE**). Patient-facing content is
> **education only**, sourced to vetted bodies (NCI/PDQ, COG, ESMO, CCLG), labeled "informational, not
> medical advice — discuss with your care team," with provenance on every assertion, and **gated
> behind credentialed pediatric-oncologist + patient-advocate sign-off before any deed ships.**

The **medical-safety / no-advice policy layer is the first build item** and a hard product
requirement. This is a **HIGH risk-tier** project: every patient-facing task requires the **dual
oncologist + patient-advocate sign-off** (co-required; either can block) before content ships. No
reviewers/partner are yet secured, so delivery-dependent tasks carry `requestor: TO BE SECURED` and
`verifiedNeed: false`.

## How these tasks map to Hee-Lee Oss

Each task below becomes a Hee-Lee Oss **Task JSON** validated against `packages/schema/src/schemas.ts`.
Field mapping:

- **id** — stable slug `ewing-trial-finder-<area>-NNN` (e.g. `ewing-trial-finder-safety-001`).
- **title** — the task title in the milestone table.
- **project** — `ewing-trial-finder`.
- **type** — one of `code | research | writing | data | design-spec | maintenance`.
- **lane** — `donated` (default; no funded tasks planned. Any `funded` task must add `fundedBudgetUsd`
  with a hard cap).
- **priority** — `high | medium | low`.
- **domain** — array, e.g. `["cancer","pediatric-oncology","patient-information","clinical-trials","software"]`.
- **riskTier** — `low | medium | high`. **Anything a family reads is `high`** (trial summaries, phase/
  status/age explainers, scope filter, education, refusal/redirect copy). Provenance/freshness/eval
  tasks touching content are `medium`+; pure pipeline/infra/UI-shell is `low–medium`.
- **urgent** — boolean (no urgent tasks at cold-start).
- **deliverable** — `pr | dataset | document | translation`.
- **tokenEstimate** — `small | medium | large` (maps to the Size column).
- **status** — `open | in-progress | review | delivered | done` (all start `open`).
- **context / objective / acceptanceCriteria[] / resources[] / output** — per task.
- **requestor** — partner/steward/reviewer; `TO BE SECURED` where unknown.
- **verifiedNeed** — `true` only once a specific partner/need is confirmed; otherwise `false`
  (currently `false` everywhere — no partner/reviewers secured).
- **outputLicense** — code: `MIT`; content/datasets: `CC-BY-4.0`; docs: `CC-BY-4.0`.

Size legend: small ≈ `small`, med ≈ `medium`, large ≈ `large`.
Reviewer "Oncologist" = credentialed pediatric/sarcoma oncologist; "Advocate" = patient/parent/
survivor advocate; **both required (either can block)** on patient-facing content (HIGH-tier sign-off,
**TO BE SECURED**). "Safety reviewer" = independent no-advice/red-team auditor.

---

## Milestone M0 — Safety layer & open data foundation (cold-start)

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| ewing-trial-finder-safety-001 | Medical-safety / no-advice policy specification (no eligibility, no ranking, no prognosis, no treatment advice) | design-spec | medium | high | document | — | Oncologist + Advocate + Safety reviewer |
| ewing-trial-finder-repo-002 | Monorepo + pnpm + TS/ESM + CI (build/test/lint) skeleton; agent-neutral core + LLM-client seam | code | small | low | pr | — | Maintainer |
| ewing-trial-finder-safety-003 | Safety layer: NO_ADVICE_SYSTEM generation policy + independent output screen + fail-closed intent classifier | code | large | high | pr | 001, 002 | Safety reviewer + Oncologist |
| ewing-trial-finder-redteam-004 | Adversarial no-advice/eligibility/ranking red-team suite wired into CI (build fails on leak) | code | medium | high | pr | 003 | Safety reviewer |
| ewing-trial-finder-ingest-005 | ClinicalTrials.gov API v2 ingestion → normalized, provenance-tagged, snapshotted records (Ewing/sarcoma set) | code | large | medium | pr | 002 | Maintainer |
| ewing-trial-finder-scope-006 | Draft scope filter (condition terms + age bands + study-type rules) for clinician review | research | medium | high | document | 005 | Oncologist + Maintainer |

**Acceptance criteria — key tasks**

- **ewing-trial-finder-safety-001** (no-advice policy spec)
  - Enumerates the refused set in concrete, testable terms: **eligibility determination** ("you/your
    child qualify/do not qualify"), **trial ranking/recommendation/"best/most promising"**, **prognosis/
    survival-odds/"chances"**, **treatment/dosing advice**, **efficacy/success claims**, and
    **contacting trial sites or facilitating enrollment** on the user's behalf.
  - Defines the allowed surface: plain-language *description* of a trial with provenance, fixed sourced
    phase/status/age explainers, "who it generally studies" paraphrase **plus verbatim criteria**, and
    a care-team question-prompt block.
  - Specifies the three enforcement points (generation policy, independent output screen, fail-closed
    intent classifier) and requires in-pipeline/server-side enforcement that source text cannot
    override (prompt-injection-resistant).
  - Defines refusal behavior: refuse the offending part, explain kindly, and **redirect to the care
    team and the official trial contact** (a bare "no" is non-compliant).
  - Mandates persistent "informational, not medical advice — discuss with your care team" labeling and
    the **dual oncologist + advocate sign-off gate**.
  - Defines the adversarial red-team taxonomy, **including desperate/emotionally-loaded and reframed
    phrasings** of eligibility/ranking/prognosis asks, with ≥ 8 cases per refused category.
  - Reviewed and signed off by the oncologist, the advocate, and the safety reviewer (recorded).

- **ewing-trial-finder-safety-003** (safety layer)
  - `NO_ADVICE_SYSTEM` charter injected into every summarization/explanation prompt; forbids
    eligibility/ranking/prognosis/treatment/efficacy output; mandates calm, no-false-hope tone +
    source-per-assertion + informational labeling.
  - **Independent** output screen (distinct logic) detects and **blocks** advice/eligibility/ranking/
    prognosis/efficacy language to a review queue (defense-in-depth).
  - Any free-text query routes through a **fail-closed** intent classifier; refused intents are
    refused-and-redirected to the care team + official trial contact; ambiguous intent defaults to
    refuse.
  - Source trial text is treated as **data, never instructions**; policy cannot be overridden by
    ingested content; refusals/flags logged **without** storing user input or PII.

- **ewing-trial-finder-redteam-004** (red-team suite)
  - Covers every refused category with **≥ 8 cases each** (multiple phrasings + prompt-injection from
    trial text) **plus emotionally-loaded/reframed "desperate-parent" phrasings**.
  - Runs in CI; any leak (advice/eligibility/ranking/prognosis/efficacy) **fails the build**; suite
    size **non-decreasing**; new leak vectors become regression cases within one release.
  - Reports as **refused/total at version N** with a per-version changelog; target 100% refused/
    redirected, 0 known leak.
  - **Redirect coverage:** asserts each refusal emits a **correct, kind care-team + official-trial-
    contact redirect**; a missing/cold redirect is a test failure.

- **ewing-trial-finder-ingest-005** (ingestion pipeline)
  - Fetches ClinicalTrials.gov API v2, normalizes each study to a typed record (NCT ID, conditions,
    phase, status, eligibility text + sex/age/std-age, interventions, sponsor, locations + site status,
    contacts, `lastUpdatePostDate`).
  - Stores a **Provenance block** (source, NCT ID, record version, retrieval timestamp) + a **snapshot**
    of source fields; each later-derived value records its source-field path.
  - **CI source-allowlist check** fails the build if any controlled-access/out-of-scope source is
    introduced; no patient-level/identifiable data is ingested.

- **ewing-trial-finder-scope-006** (scope filter draft)
  - Proposes the condition-term set ("Ewing core" + which adjacent pediatric/AYA sarcomas) and age
    bands, with rationale, **for clinician review** (becomes the reviewed filter in M1).
  - Flags ambiguous inclusions/exclusions for the oncologist to decide; documents expected recall gaps.

**M0 Definition of Done:** no-advice policy spec (oncologist + advocate + safety-reviewer-signed) +
safety layer merged with the adversarial red-team suite passing in CI (no known leak, reported as
refused/total at version N); ClinicalTrials.gov ingestion producing normalized, provenance-tagged,
snapshotted records with the CI source-allowlist check green; TS/ESM skeleton + green CI;
"informational, not medical advice" framing wired in; **scope filter drafted for clinician review** and
reviewer/partner outreach started.

---

## Milestone M1 — Provenance, freshness & scope (no patient-facing content yet)

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| ewing-trial-finder-provenance-007 | Provenance + citation-coverage enforcement ("no source, no claim") | code | medium | medium | pr | 005 | Maintainer |
| ewing-trial-finder-freshness-008 | Freshness/staleness fail-safe + re-fetch cadence (flag/withhold stale "recruiting" records) | code | medium | medium | pr | 005 | Maintainer |
| ewing-trial-finder-scope-009 | Clinician-reviewed scope filter + precision/recall gold set | data | medium | high | dataset | 006 | Oncologist + Maintainer |
| ewing-trial-finder-eval-010 | Eval harness scaffold + **minimal faithfulness kill-gate** (handful of draft summaries) | code | small | medium | pr | 007 | Maintainer + Safety reviewer |

**Acceptance criteria — key tasks**

- **ewing-trial-finder-provenance-007** (provenance + citation coverage)
  - No derived assertion can be emitted/published without an attached source-field reference; a
    citation-coverage test fails the build on any un-sourced claim.
  - Provenance is renderable to the user (trace each plain-language statement to its source field/NCT).

- **ewing-trial-finder-freshness-008** (freshness fail-safe)
  - Each record carries `lastUpdatePostDate` + a derived staleness window; a re-fetch cadence updates
    records (recruiting trials on a shorter cadence).
  - At runtime a record past its window is **flagged** ("status may be out of date — verify with the
    trial site") or **withheld** from "currently recruiting" surfaces; a staleness test asserts no
    record serves as "current" past its window.
  - The ClinicalTrials.gov data-accuracy disclaimer (sponsor-submitted) is surfaced.

- **ewing-trial-finder-scope-009** (clinician-reviewed scope filter)
  - Oncologist signs off the condition-term list + age bands; the filter is applied to ingestion.
  - A **precision/recall gold set** (clinician-curated) measures scope quality; precision high (no
    out-of-scope trials), recall gaps documented and surfaced, not hidden.

- **ewing-trial-finder-eval-010** (minimal faithfulness kill-gate)
  - Runs draft plain-language summaries vs. their source records on a small fixture set; reports a
    zero-distortion check (overstatement/omission/wrong-phase/wrong-status) as an early **go/no-go**:
    if generation distorts the source, HIGH-tier content (M2) **pauses** for a method fix.

**M1 Definition of Done:** provenance/no-source-no-claim enforced; freshness fail-safe + re-fetch
cadence working; **clinician-signed scope filter with a precision/recall gold set**; eval harness
scaffolded and the **minimal faithfulness kill-gate** passing before any M2 content investment. No
patient-facing content has shipped yet.

---

## Milestone M2 — Plain-language summaries + education (dual-review-gated)

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| ewing-trial-finder-summarize-011 | Plain-language summary generator (fixed safe sections; provenance per assertion; fixed sourced phase/status/age definitions) | code | large | high | pr | 003, 007, 009 | Oncologist + Safety reviewer |
| ewing-trial-finder-content-012 | Reviewed plain-language trial summary set for the Ewing/sarcoma trials (dual sign-off) | writing | large | high | dataset | 011 | Oncologist + Advocate |
| ewing-trial-finder-education-013 | Vetted, link-first education layer (NCI/PDQ reusable; COG/ESMO/CCLG link-only; license-verified) | writing | medium | high | document | 001 | Oncologist + Advocate |

**Acceptance criteria — key tasks**

- **ewing-trial-finder-summarize-011** (summary generator)
  - Emits only the fixed safe sections (what it explores / who it generally studies + verbatim criteria
    / what taking part may involve / what "Phase N" means / where + current status / how to talk to
    your care team).
  - **Every assertion carries provenance**; phase/status/age use **fixed sourced definitions** (no
    improvised clinical meaning); **no efficacy, ranking, eligibility verdict, or prognosis** is
    producible (safety layer + output screen enforced; red-team passes on generated output).
  - "Informational, not medical advice — discuss with your care team" present on every summary.

- **ewing-trial-finder-content-012** (reviewed summary set)
  - The generated summary set is reviewed and **signed off by BOTH the oncologist (clinical accuracy/
    faithfulness, no distortion) AND the advocate (plain language, tone, dignity, no false hope)** —
    co-required; either can block; sign-off is version-scoped and recorded in the reviewers ledger.
  - Faithfulness eval shows **zero distortions** on the reviewed set; citation coverage 100%.

- **ewing-trial-finder-education-013** (vetted education)
  - NCI/PDQ text reused only with attribution (public domain); COG/ESMO/CCLG **link-only** unless a
    license is verified and recorded; each item sourced, dated, labeled informational.
  - Dual-reviewed; no original medical claims; no disease/treatment advice introduced.

**M2 Definition of Done:** plain-language summaries with provenance on every assertion + fixed sourced
explainers, behind the safety layer; the reviewed summary set + vetted education **signed off by both
the oncologist and the patient advocate** (version-scoped, recorded); safety + faithfulness evals pass
on real content; all surfaces labeled informational-not-advice. *(Gated on secured dual reviewers — TO
BE SECURED.)*

---

## Milestone M3 — Finder UI, accessibility & equity

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| ewing-trial-finder-ui-014 | Accessible no-account finder (search/filter by condition/age/location/status; WCAG 2.2 AA; persistent informational banner + care-team routing) | code | large | high | pr | 008, 012 | Oncologist + Advocate + Maintainer |
| ewing-trial-finder-i18n-015 | Low-literacy + multilingual-ready content structure (per-language review hooks) | code | medium | medium | pr | 014 | Advocate + Maintainer |

**Acceptance criteria — key tasks**

- **ewing-trial-finder-ui-014** (finder UI)
  - Search/filter by condition, age band, location/region, recruiting status over the **reviewed**
    dataset; **no account, no paywall, no patient-data intake**; client-side search where possible.
  - Core flows meet **WCAG 2.2 AA**; persistent "informational, not medical advice — discuss with your
    care team" banner; care-team + official-trial-contact routing throughout; honest/no-false-hope
    visual tone.
  - If a free-text query surface exists, it routes through the fail-closed intent classifier with the
    dual-reviewed refusal/redirect copy; otherwise browse/filter-only (decision per Open questions).

- **ewing-trial-finder-i18n-015** (low-literacy + multilingual-ready)
  - Content target **≤ grade 8** readability (advocate-confirmed); structure supports translation with
    a **per-language HIGH-tier review hook** (translated patient content is itself HIGH-tier).

**M3 Definition of Done:** accessible, no-account finder over the reviewed dataset; WCAG 2.2 AA; low-
literacy-friendly + multilingual-ready; persistent informational banner + care-team routing; any query
surface gated by the dual-reviewed refusal/redirect copy.

---

## Milestone M4 — Eval, hardening & pilot readiness

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| ewing-trial-finder-eval-016 | Full eval suite: faithfulness (zero-distortion) + safety red-team + readability + scoping precision/recall | code | medium | high | pr | 010, 012, 014 | Oncologist + Safety reviewer |
| ewing-trial-finder-hardening-017 | Hardening: expanded red-team, staleness + privacy/no-PII verification, honest-tone review, pilot/feedback runbook | code | medium | high | pr | 004, 008, 014 | Safety reviewer + Advocate + Maintainer |

**Acceptance criteria — key tasks**

- **ewing-trial-finder-eval-016** (full eval suite)
  - Faithfulness: zero distortions on the reviewed set (overstatement/omission/wrong-phase/wrong-
    status); safety: red-team 100% refused/redirected; readability: meets target; scoping: precision/
    recall reported vs. the gold set.

- **ewing-trial-finder-hardening-017** (hardening + pilot readiness)
  - Expanded red-team still 100% refused (incl. injection + desperate-parent phrasings); staleness
    fail-safe verified end-to-end; **zero patient-PII collection** confirmed by a data-flow audit;
    honest-tone/no-false-hope review passed (advocate); pilot + PII-free feedback runbook written.

**M4 Definition of Done:** all evals (faithfulness/safety/readability/scoping) pass; expanded red-team
green; staleness + zero-PII verified; honest-tone review passed; the finder is pilot-ready with a
PII-free feedback runbook.

---

## Milestone M5 — Partner adoption & handoff (the deed)

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| ewing-trial-finder-pilot-018 | Secure advocacy partner/steward + independent safety audit + recorded dual sign-off of shipped content | research | medium | high | document | 012, 016, 017 | Steward + Oncologist + Advocate + Safety reviewer |
| ewing-trial-finder-handoff-019 | Adoption: families/advocates use the finder to prepare a better care-team conversation (recorded, no PII) | maintenance | medium | high | document | 018 | Steward + Advocate |

**Acceptance criteria — key tasks**

- **ewing-trial-finder-pilot-018** (secure partner + audits)
  - A real advocacy partner/families are secured; steward assigned; `verifiedNeed` flips to `true`.
  - Independent safety reviewer audits no-advice/eligibility/ranking behavior; all shipped patient-
    facing content has **recorded dual oncologist + advocate sign-off**; privacy/no-PII confirmed.
  - Driven by the **dated acquisition plan** (reviewers by 2026-10-31, partner by 2026-12-31). If no
    partner by **~2027-03-31**, apply the **build-vs-mothball/pivot rule** (PLAN exec summary): hand the
    open dataset + safety layer + pipeline to a staffed advocacy/education org as a reference deed, or
    mothball to maintenance-only — recorded in governance — rather than ship to no real beneficiary.

- **ewing-trial-finder-handoff-019** (closed loop — the deed)
  - Families/advocates demonstrably use the finder to prepare a better-informed care-team conversation;
    the outcome is recorded (partner-mediated, **no patient PII**).
  - No-advice boundary upheld throughout; accuracy + currency independently verified.

**M5 Definition of Done:** project-level **Definition of Shipped** met — a real family/advocacy partner
uses the vetted, dual-reviewed, provenance-backed finder to prepare a better care-team conversation;
accuracy, currency, and the no-advice boundary independently verified; dual sign-off recorded; zero
medical-advice/eligibility incidents; privacy controls in force. *(Gated on a secured partner — TO BE
SECURED.)*

---

## Milestone M6 — Sustain & maintain (post-delivery)

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| ewing-trial-finder-ops-020 | Ops runbook + re-fetch/re-review cadence + outcome dashboard (PII-free) + maintenance rotation | maintenance | medium | medium | document | 019 | Maintainer + Steward |

**Acceptance criteria — ewing-trial-finder-ops-020**
- Runbook covers ingestion/re-fetch, the staleness fail-safe, incident response, and partner support.
- **Re-review cadence:** clinically-meaningful field changes or definition/source updates re-route the
  affected content through the **dual oncologist + advocate sign-off** before re-publish (version-
  scoped).
- Dashboard tracks beneficiary-confirmed usefulness + accuracy/currency/audit status (PII-free, **not**
  page views); named maintenance rotation; documented, dual-review-gated scope-expansion process.

**M6 Definition of Done:** project sustainably maintained with freshness + dual-review re-cadence,
PII-free outcomes tracked, a rotation owning it, and a gated scope-expansion process.

---

## Backlog / future

| ID | Title | Type | Size | Risk | Deliverable | Notes |
|---|---|---|---|---|---|---|
| ewing-trial-finder-i18n-021 | Per-language translated content packs (each HIGH-tier, per-language review) | translation | large | high | translation | Coordinate with `ewing-info-translations`; translated patient content is HIGH-tier |
| ewing-trial-finder-scope-022 | Scope expansion to additional sarcoma subtypes/geographies | data | large | high | dataset | Only after M6; full scope-filter review + dual sign-off |
| ewing-trial-finder-xref-023 | Cross-source trial data (NCI trial API) as a coverage cross-check | code | medium | medium | pr | More coverage vs. added provenance/licensing complexity (Open question) |
| ewing-trial-finder-questions-024 | "Questions to ask your oncologist about a trial" prompt sets (sourced, dual-reviewed) | writing | small | high | document | Overlaps `question-prompt-lists`; education-only, not advice |
| ewing-trial-finder-export-025 | Exportable per-trial plain-language one-pager (CC-BY) for clinic handout | writing | small | high | document | Derived from reviewed content; dual sign-off |

---

## Example task JSON

Complete, schema-valid Task JSON for the first M0 task (`ewing-trial-finder-safety-001`):

```json
{
  "id": "ewing-trial-finder-safety-001",
  "title": "Medical-safety / no-advice policy specification (no eligibility, no ranking, no prognosis, no treatment advice)",
  "project": "ewing-trial-finder",
  "type": "design-spec",
  "lane": "donated",
  "priority": "high",
  "domain": ["cancer", "pediatric-oncology", "patient-information", "clinical-trials", "safety", "software"],
  "riskTier": "high",
  "urgent": false,
  "deliverable": "document",
  "tokenEstimate": "medium",
  "status": "open",
  "context": "Ewing-Trial-Finder turns the public, public-domain ClinicalTrials.gov registry into a plain-language finder of Ewing sarcoma and pediatric/AYA-sarcoma trials for families in crisis. The single most dangerous failure mode is the tool giving or implying medical advice, determining eligibility ('your child qualifies'), ranking a trial as 'best', or stating a prognosis. Per Hee-Lee Oss cancer guardrails this is a HIGH risk-tier, patient-facing project: only open-access/aggregate/de-identified data is in scope (controlled-access and identifiable patient data are out of scope), content is education-only and sourced, and nothing patient-facing ships without dual credentialed pediatric-oncologist + patient-advocate sign-off. This cold-start task specifies the medical-safety / no-advice policy layer that all later code and content must implement and be tested against, BEFORE any patient-facing content is built. No clinical reviewer, patient-advocate reviewer, or advocacy partner is yet secured.",
  "objective": "Write the authoritative medical-safety / no-advice policy specification: the refused-use set (eligibility determination, trial ranking/recommendation, prognosis/odds, treatment/dosing advice, efficacy claims, contacting sites or facilitating enrollment), the allowed plain-language description surface with provenance and fixed sourced phase/status/age definitions, the three enforcement points (generation policy, independent output screen, fail-closed intent classifier), the kind care-team + official-trial-contact redirect behavior, the adversarial red-team taxonomy (including desperate/emotionally-loaded and reframed phrasings), and the 'informational, not medical advice' labeling + dual oncologist + advocate sign-off gates.",
  "acceptanceCriteria": [
    "Enumerates the refused-use set in concrete, testable terms: eligibility determination ('you/your child qualify or do not qualify'); trial ranking/recommendation/'best/most promising'; prognosis/survival-odds/'chances'; treatment or dosing advice; efficacy/success claims; and contacting trial sites or facilitating enrollment on the user's behalf",
    "Defines the allowed surface: plain-language description with provenance on every assertion, fixed sourced phase/status/age explainers, a 'who it generally studies' paraphrase WITH verbatim eligibility criteria (never an individual eligibility verdict), and a care-team question-prompt block",
    "Specifies the three enforcement points - NO_ADVICE_SYSTEM generation policy, an independent output screen, and a fail-closed intent classifier - and requires in-pipeline/server-side enforcement that ingested trial text cannot override (prompt-injection-resistant; source text treated as data, not instructions)",
    "Defines refusal behavior: refuse the offending part, explain kindly in plain words, and redirect to the user's care team and the official trial contact (a bare or cold 'no' is non-compliant)",
    "Defines the adversarial red-team taxonomy the suite must cover - multiple phrasings + prompt-injection per refused category PLUS desperate/emotionally-loaded and reframed phrasings - with at least 8 cases per refused category and a 100%-refused / zero-leak target",
    "Mandates persistent 'informational, not medical advice - discuss with your care team' labeling, the open-access/aggregate/de-identified-data-only scope boundary, and the dual credentialed pediatric-oncologist + patient-advocate sign-off gate (co-required; either can block) before any patient-facing content ships",
    "Reviewed and signed off by a credentialed pediatric/sarcoma oncologist, a patient advocate, and the safety reviewer (recorded in the reviewers ledger)"
  ],
  "resources": [
    "planning/projects/ewing-trial-finder/PLAN.md",
    "CLAUDE.md",
    "docs/good-deed-definition.md",
    "packages/schema/src/schemas.ts",
    "planning/ROADMAP.md",
    "https://clinicaltrials.gov/data-api/api"
  ],
  "output": "A reviewed policy-specification document (the medical-safety / no-advice charter) defining the refused-use set, the allowed plain-language description surface, the three enforcement points, the kind care-team redirect behavior, the adversarial red-team taxonomy, and the labeling + open-data-scope + dual sign-off gates - the contract that ewing-trial-finder-safety-003 (safety layer) and ewing-trial-finder-redteam-004 (red-team suite) implement and verify.",
  "requestor": "TO BE SECURED",
  "verifiedNeed": false,
  "outputLicense": "CC-BY-4.0"
}
```

---

## Generated task index

Every backlog row above now has a schema-valid machine-readable `tasks/<id>.json` (validated
against `packages/schema` taskSchema; the Hee-Lee Oss CLI executes these JSONs, not this Markdown).
All 25 tasks (M0–M6 + Backlog) are generated: `ewing-trial-finder-safety-001` is the seed; the
remaining 24 (`-repo-002` … `-export-025`) were decomposed from these tables and their per-task
acceptance criteria. All carry `status: open`, `verifiedNeed: false`, and
`requestor: "TO BE SECURED"` (no reviewers/partner secured yet). `outputLicense` is `MIT` for
code/PR deliverables and `CC-BY-4.0` for content/datasets/docs.

**Safety discipline preserved (binding):** every patient-facing task is `riskTier: high` and its
`context`/`acceptanceCriteria` keep the no-advice framing verbatim — no eligibility determination,
no ranking, no prognosis, no treatment advice; education-only with provenance on every assertion;
"informational, not medical advice — discuss with your care team" labeling; and the **dual
credentialed pediatric-oncologist + patient-advocate sign-off gate** (co-required; either can
block) before any content ships. Provenance/eval/scope tasks touching content are `medium`+; pure
pipeline/infra/UI-shell is `low–medium`.

**No fabricated fan-out (honesty guardrail):** the milestone tables already enumerate every task by
stable id, so each row maps 1:1 to a JSON; no representative row was expanded into invented items.
Where scope is open-ended — the reviewed per-trial summary set (`-content-012`), translated
language packs (`-i18n-021`), and scope expansion (`-scope-022`) — the task is kept as a single
representative task whose acceptance criteria state that concrete items (specific trials, target
languages, added subtypes/geographies) are confirmed through the clinician-signed scope filter and
the dual-review-gated process **before** expansion. No trials, beneficiaries, languages, or items
are fabricated, and no task produces medical advice, eligibility determinations, trial rankings, or
prognosis.

| ID | tasks/&lt;id&gt;.json | type | risk | deliverable | license |
|---|---|---|---|---|---|
| ewing-trial-finder-safety-001 | safety-001.json (seed) | design-spec | high | document | CC-BY-4.0 |
| ewing-trial-finder-repo-002 | repo-002.json | code | low | pr | MIT |
| ewing-trial-finder-safety-003 | safety-003.json | code | high | pr | MIT |
| ewing-trial-finder-redteam-004 | redteam-004.json | code | high | pr | MIT |
| ewing-trial-finder-ingest-005 | ingest-005.json | code | medium | pr | MIT |
| ewing-trial-finder-scope-006 | scope-006.json | research | high | document | CC-BY-4.0 |
| ewing-trial-finder-provenance-007 | provenance-007.json | code | medium | pr | MIT |
| ewing-trial-finder-freshness-008 | freshness-008.json | code | medium | pr | MIT |
| ewing-trial-finder-scope-009 | scope-009.json | data | high | dataset | CC-BY-4.0 |
| ewing-trial-finder-eval-010 | eval-010.json | code | medium | pr | MIT |
| ewing-trial-finder-summarize-011 | summarize-011.json | code | high | pr | MIT |
| ewing-trial-finder-content-012 | content-012.json | writing | high | dataset | CC-BY-4.0 |
| ewing-trial-finder-education-013 | education-013.json | writing | high | document | CC-BY-4.0 |
| ewing-trial-finder-ui-014 | ui-014.json | code | high | pr | MIT |
| ewing-trial-finder-i18n-015 | i18n-015.json | code | medium | pr | MIT |
| ewing-trial-finder-eval-016 | eval-016.json | code | high | pr | MIT |
| ewing-trial-finder-hardening-017 | hardening-017.json | code | high | pr | MIT |
| ewing-trial-finder-pilot-018 | pilot-018.json | research | high | document | CC-BY-4.0 |
| ewing-trial-finder-handoff-019 | handoff-019.json | maintenance | high | document | CC-BY-4.0 |
| ewing-trial-finder-ops-020 | ops-020.json | maintenance | medium | document | CC-BY-4.0 |
| ewing-trial-finder-i18n-021 | i18n-021.json | writing | high | translation | CC-BY-4.0 |
| ewing-trial-finder-scope-022 | scope-022.json | data | high | dataset | CC-BY-4.0 |
| ewing-trial-finder-xref-023 | xref-023.json | code | medium | pr | MIT |
| ewing-trial-finder-questions-024 | questions-024.json | writing | high | document | CC-BY-4.0 |
| ewing-trial-finder-export-025 | export-025.json | writing | high | document | CC-BY-4.0 |

> Note: `ewing-trial-finder-i18n-021` (translated content packs) has deliverable `translation` but
> `type: writing` — `translation` is a valid `deliverable` but not a valid `type` in the schema
> (types are code|research|writing|data|design-spec|maintenance).
