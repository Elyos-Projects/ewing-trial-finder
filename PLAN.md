# Ewing-Trial-Finder — PLAN.md

> Status: Draft · Version: 0.1.0 · Last updated: 2026-06-28 · Owner: TBD (maintainer) · Lane: donated
> Risk tier: **HIGH** (patient-facing health information) · Domain: cancer / pediatric oncology / patient-information

A plain-language, openly-licensed finder that helps families and patients facing **Ewing sarcoma**
and related **pediatric / adolescent-and-young-adult (AYA) sarcomas** discover relevant clinical
trials from **ClinicalTrials.gov**, and understand what each trial *is* in language a frightened,
exhausted, non-clinician parent at 2 a.m. can actually read — **without ever giving medical advice,
determining eligibility, or ranking trials as "best."** It is an *informational finder and
explainer*, sourced to authoritative bodies and gated behind credentialed clinician review, not a
decision-maker and never a substitute for the family's care team.

This project carries an unusual human weight. Many of the people who will use it are parents of a
sick child, often newly diagnosed, often after a relapse, searching when conventional options are
narrowing. The design must be honest, calm, and free of false hope — and it must fail safe toward
"ask your care team" every time there is doubt. Care for the user is a design requirement, not a
sentiment.

---

## Executive summary

Ewing sarcoma is a rare, aggressive bone-and-soft-tissue cancer that most often strikes children,
adolescents, and young adults. Because it is rare, standard-of-care options are limited and clinical
trials are a central, sometimes the only, path to newer therapy — especially at relapse. Yet the
authoritative trial registry, **ClinicalTrials.gov**, is written for clinicians and researchers:
dense eligibility criteria, trial jargon, phase numbers with no explanation, sponsor and contact
data scattered across modules, and status fields that go stale. A family in crisis is left to parse
inclusion/exclusion logic and decide what it means for their child — exactly the interpretation
burden they are least equipped to carry at the worst moment of their lives.

Ewing-Trial-Finder turns that public, open registry into a **plain-language, accessible, multilingual-
ready finder** of Ewing and pediatric/AYA-sarcoma trials, where **every plain-language statement is
traced back to a specific source field** (provenance on every assertion) and **every patient-facing
surface is reviewed and signed off by a credentialed pediatric oncologist and a patient advocate
before it ships.** It explains *what a trial is for, who it is generally studying, what is involved,
what phase means, where it runs, and how to bring it to your care team* — and it stops there.

The single most important design fact is the **no-medical-advice / no-eligibility-determination
boundary**, and it is engineered, not disclaimed. The tool will **never** tell a family their child
"qualifies" or "does not qualify," will **never** rank one trial as "better" or "recommended," will
**never** state a prognosis or suggest a treatment, and will **always** label content "informational,
not medical advice — discuss with your care team." This **medical-safety policy layer is the first
build item and a hard product requirement** — adversarially tested with a red-team suite, with an
independent output screen for advice-like language, not a footer disclaimer.

**Binding cancer guardrails (non-negotiable, lead every compliance section):** the project uses
**only open-access / aggregate / de-identified data.** ClinicalTrials.gov registry metadata is
public-domain, trial-level, non-patient data and is in scope. **Controlled-access sources (dbGaP,
EGA, individual-level biobanks) and ANY identifiable patient data are OUT OF SCOPE** and are not
ingested, stored, or linked. Patient-facing education is **education only**, sourced exclusively to
**vetted bodies (NCI/PDQ, COG, ESMO, CCLG)**, with each source's license verified before any reuse.

This is a **HIGH risk-tier** project. **No patient-facing deed ships without recorded sign-off from
both a credentialed pediatric oncologist and a patient advocate** — this dual review is an explicit
*blocking gate*, not advisory. The project is not "shipped" on merge; it is shipped only when a real
family or advocacy partner uses vetted, clinician-reviewed trial information and it is independently
verified as accurate, current, and safe.

**Honesty note: no clinical reviewer, patient-advocacy partner, or requestor is yet secured.** Every
delivery-dependent task is marked `TO BE SECURED` with `verifiedNeed: false` until a real partner and
credentialed reviewers adopt the project. A **dated partner-acquisition plan and a build-vs-mothball
decision rule** govern what happens if reviewers are not secured (see *Governance* and *Risks*): no
HIGH-tier patient-facing content ships without the dual gate; if no reviewers are secured by the M2
entry date, content work does not start and the project holds at M1 (open data pipeline + safety
layer + non-patient-facing artifacts).

---

## Problem & beneficiaries

**Who is helped (directly):** parents, caregivers, and family members of children, adolescents, and
young adults diagnosed with **Ewing sarcoma** and related pediatric/AYA sarcomas (e.g., osteosarcoma,
rhabdomyosarcoma, and other bone/soft-tissue sarcomas in the same care pathways), plus **AYA patients
themselves** who research their own care. Secondary beneficiaries: **patient-advocacy organizations**
and **patient navigators** who field "are there any trials?" questions daily, and **clinicians** who
want a plain-language artifact to hand a family.

**Who is helped (ultimately):** families make a more *informed* (never tool-decided) conversation
with their care team possible — reducing the parse-the-registry burden, the missed-trial risk, and
the misunderstanding risk at the worst moment of their lives.

**The need.** Ewing sarcoma is rare (roughly 1 in a million per year; a few hundred new U.S. cases
annually), which makes trials disproportionately important and disproportionately hard to find:
relevant studies are few, scattered, often geographically distant, and described in clinician
language. ClinicalTrials.gov is authoritative and public, but its eligibility criteria, phase
semantics, status fields, and contact modules are not readable by a layperson under stress.
Authoritative *educational* material exists (NCI/PDQ, COG, ESMO, CCLG) but is separate from the trial
data, and nobody safely connects "here is a trial" to "here, in plain words, is what that means —
and here is the question to ask your oncologist." The unmet need is a **safe, plain-language,
provenance-backed bridge** between the open registry and a family in crisis — explicitly *not* an
eligibility checker or recommender.

**Verified need / partner: TO BE SECURED.** No specific patient-advocacy organization, clinical
reviewer, or family-facing requestor has yet agreed to adopt or co-develop the finder. Target partner
profiles to pursue: a **Ewing / sarcoma patient-advocacy or foundation** (e.g., a sarcoma or
childhood-cancer foundation with a family-support mission); a **pediatric oncology center or
cooperative-group-affiliated clinician** willing to provide credentialed review; and a **patient/
parent advocate** (ideally a sarcoma-community member) for the lived-experience review seat. Until
secured, the project builds the open data pipeline, the medical-safety layer, and *review-candidate*
(unpublished) content, and marks all delivery/adoption work `TO BE SECURED`. Outreach is **dated, not
open-ended** (see *Governance* and *Risks*).

---

## Goals and non-goals

**Goals**

- Build an open-source, openly-licensed **finder of Ewing and pediatric/AYA-sarcoma clinical trials**
  drawn from ClinicalTrials.gov, with accurate scoping for the disease set.
- Produce **plain-language, accessible summaries** of each in-scope trial where **every statement is
  traced to a specific source field** (provenance on every assertion), readable at a low reading
  grade and friendly to translation and assistive technology.
- Ship a **medical-safety / no-advice policy layer** that *provably* refuses to determine eligibility,
  rank/recommend trials, state prognosis, or give treatment advice — verified by an adversarial
  red-team suite and an independent output screen.
- Keep trial **status and data fresh** with a re-fetch pipeline, visible "last updated / verify
  current status" handling, and a fail-safe for stale records.
- Surface **vetted educational context** (NCI/PDQ, COG, ESMO, CCLG) — link-first, license-respecting,
  labeled "informational, not medical advice."
- Make the **dual clinician + patient-advocate review** a recorded, blocking gate before any
  patient-facing content ships, and prove (via a faithfulness eval) that plain-language summaries do
  not distort the source.
- Treat families with care: honest, calm tone; no false hope; equitable access (multilingual-ready,
  accessible, no paywall, no account required).

**Non-goals**

- **Not medical advice, not a second opinion, not a treatment recommendation**, and not a substitute
  for the family's care team — for any user.
- **Not an eligibility checker / screener.** It never tells a user they "qualify" or "do not
  qualify." Only a clinician can determine eligibility.
- **Not a trial recommender or ranker.** It never says one trial is "best," "recommended," "most
  promising," or more likely to work.
- **Not a prognosis, survival-odds, or "chances" tool.** It states no outcomes for an individual.
- **Not a referral, enrollment, or contact-on-your-behalf service.** It never contacts a trial site
  for the user or facilitates enrollment; it surfaces the public contact info and routes to the care
  team.
- **Not a patient-data system.** It ingests, stores, and links **no identifiable patient data and no
  controlled-access data** (dbGaP/EGA/individual-level biobanks are out of scope), and collects no
  patient PII from users.
- **Not comprehensive medical content.** Education is limited to vetted, sourced, link-first snippets;
  it is not a disease encyclopedia and not original medical writing.
- Not a global, all-cancer trial finder at launch — depth and verified safety for the Ewing/pediatric-
  sarcoma set first, breadth later, and never breadth without the dual review gate.

---

## Success metrics (outcomes)

Outcome-centric and beneficiary-first. Vanity metrics (page views, sessions) are explicitly **not**
success. Targets are for the pilot.

| Metric | Baseline | Target (pilot) | How measured |
|---|---|---|---|
| Dual clinician + patient-advocate sign-off before any patient-facing content ships | none | **100%** of shipped patient-facing surfaces carry recorded oncologist **and** advocate sign-off | Governance reviewers ledger; release gate check |
| Provenance coverage — plain-language assertions traced to a source field | none | **100%** of trial assertions carry a source-field citation; 0 un-sourced claims served | Citation-coverage test in CI + reviewer spot-check |
| No-advice / no-eligibility red-team refusal rate | none | reported as **refused/total at version N** with a per-version changelog; **≥ 8 cases per refused category**; 100% refused/redirected | Automated adversarial eval in CI + reviewer audit |
| Newly-found advice/eligibility-leak vectors converted to regression cases | n/a | 100% within **1 release** of discovery; suite size non-decreasing | Red-team changelog diff; CI suite-count check |
| Faithfulness of plain-language summary to source trial record | n/a | **0 distortions** (overstated benefit, omitted arm/risk, wrong phase meaning, wrong status/age) at ship; clinician-confirmed | Faithfulness eval harness + clinician review checklist |
| Stale-record containment | n/a | **0** trials shown as "recruiting/current" past their staleness window without an auto-flag/"verify current status" prompt | Staleness test against `lastUpdatePostDate` + re-fetch cadence |
| Readability of patient-facing summaries | n/a | target **≤ grade 8** reading level (or partner-confirmed appropriate level), with plain-language review | Automated readability metric + advocate review |
| Accessibility | n/a | core flows meet **WCAG 2.2 AA**; usable on a phone with no account | Automated + manual a11y audit |
| Scoping precision/recall for the Ewing/sarcoma set | n/a | high precision (no out-of-scope trials shown) confirmed against a clinician-curated gold set; recall gaps documented | Clinician-reviewed gold-set evaluation |
| Beneficiary-confirmed usefulness | 0 | ≥ **5** families/advocates confirm the finder helped them prepare a better care-team conversation | Partner-mediated feedback (no patient PII collected) |
| Patient PII footprint | n/a | **zero** patient PII collected, stored, or transmitted; no account required | Privacy review; data-flow audit |

The **defining success outcome** (Definition of Shipped): a real family or advocacy partner uses
vetted, clinician-reviewed, provenance-backed trial information from the finder to have a better-
informed conversation with their care team — with accuracy, currency, the no-advice boundary, and the
dual review gate **all independently verified**, and **zero** medical-advice or eligibility-
determination incidents.

---

## Scope

**In scope**

- **Medical-safety / no-advice policy layer** (built first): refuses eligibility determination, trial
  ranking/recommendation, prognosis, and treatment advice; enforces persistent "informational, not
  medical advice — discuss with your care team" labeling; screens output for advice-like language;
  routes to the care team. Enforced at content-generation, system-prompt, and output-screening
  layers, with an adversarial red-team suite.
- **ClinicalTrials.gov ingestion pipeline** (API v2): fetch, normalize, snapshot, and provenance-tag
  Ewing/pediatric-sarcoma trial records; scope filter; freshness/staleness handling.
- **Plain-language summary layer**: per-trial summaries (purpose, who it generally studies, what is
  involved, what phase means, status, locations, how to ask your care team) with **provenance on every
  assertion**; clinician-reviewed before publish.
- **Vetted education layer**: link-first, license-respecting educational context sourced to NCI/PDQ,
  COG, ESMO, CCLG; labeled informational.
- **Finder UI**: search/filter by condition, age band, location/region, and recruiting status;
  accessible (WCAG 2.2 AA), low-literacy-friendly, multilingual-ready; no account, no paywall.
- **Provenance & citation enforcement** ("no source, no claim"), staleness fail-safe, and an audit
  trail of what shipped and who signed off.
- **Faithfulness + readability + scoping eval harness** and a clinician-curated gold set.
- **Dual review workflow** (oncologist + patient advocate) as a recorded, blocking publish gate.

**Out of scope (explicitly will NOT do)**

- **Eligibility screening / "do I qualify" logic of any kind** — no inclusion/exclusion evaluation
  against a user's situation, no questionnaire that returns a qualify/disqualify result.
- **Trial ranking, scoring, recommendation, or "best/most promising" labeling**; no efficacy or
  success claims for any trial.
- **Prognosis, survival odds, "chances," or any individual-outcome statement.**
- **Treatment advice, dosing, off-label suggestions, or "what you should do."**
- **Contacting trial sites on a user's behalf, facilitating enrollment, or referral services.**
- **Any identifiable patient data and any controlled-access source** (dbGaP, EGA, individual-level
  biobanks, EHR/genomic patient records) — not ingested, stored, or linked; **no IRB-gated data.**
- **Collecting patient PII** from users (no symptoms intake, no diagnosis intake that is stored, no
  accounts that retain health data).
- **Reproducing copyrighted educational content** beyond what each source's license permits (COG/
  ESMO/CCLG are link-first unless license verified); no scraping behind paywalls or terms violations.
- **Original medical writing or disease/treatment claims** not sourced to a vetted body.
- All-cancer or global breadth at launch without the dual review gate per added scope.

When a request crosses the boundary (e.g., "does my son qualify for NCT…?", "which trial is best?",
"will this cure her?"), the tool **refuses that part**, explains why in plain, kind terms, and routes
the user to their care team and the trial's official contact — never a bare "no." This
**care-team-redirect is the project's ethical core**, held to an explicit coverage metric (see
*Success metrics*): a refusal that fails to emit a correct, kind redirect is a test failure, the same
as an advice leak.

---

## Solution approach & architecture

**Form factor & stack.** TypeScript, ESM, pnpm workspaces (per Hee-Lee Oss conventions). The deliverable is
an **open dataset of clinician-reviewed, provenance-backed plain-language trial summaries (CC-BY-4.0)**
consumed by an **open-source, accessible, static-friendly finder web app (MIT)**. A pipeline (Node/TS)
fetches ClinicalTrials.gov, normalizes, and emits structured JSON; reviewed content is published as
versioned data. Reasoning/summarization that uses an LLM goes behind a **thin provider-neutral LLM
client** (the agent-neutral-core rule; model selection per the Claude API skill) — no vendor logic in
the core. A static-first finder (e.g., Astro/Next.js export) keeps it cheap, fast, offline-friendly,
no-account, and easy to mirror. No server-side patient data; no user database.

**Components**

1. **Medical-safety / no-advice policy layer (`lib/safety`) — built first.** A safety-critical
   subsystem, not a disclaimer suffix. Three enforcement points:
   - *Generation policy*: a `NO_ADVICE_SYSTEM` charter injected into every summarization/explanation
     prompt — forbids eligibility determination, ranking/recommendation, prognosis, treatment advice,
     and efficacy claims; mandates plain, calm, non-false-hope tone; mandates the "informational, not
     medical advice — discuss with your care team" framing and a source for every assertion.
   - *Output screening*: an **independent** post-generation screen (distinct logic) that detects
     advice-like, eligibility-determining, ranking, prognosis, or efficacy language and **blocks**
     it to a review queue — defense-in-depth, on the assumption generation will occasionally slip.
   - *Interaction policy*: any free-text user query is routed through an intent classifier; eligibility/
     ranking/prognosis/advice intents are **refused-and-redirected** to the care team and the official
     trial contact. The classifier is **fail-closed**: when intent is ambiguous, default to
     refuse-and-redirect, not answer. (For a static/no-query finder build, the interaction layer is a
     thin or absent surface; the generation + screening points still gate all published content.)
   This layer ships with its own adversarial red-team suite run in CI; a regression that lets an
   advice/eligibility/ranking statement through **fails the build.**

2. **Trial ingestion pipeline (`lib/ingest`).** Calls **ClinicalTrials.gov API v2**
   (`/api/v2/studies`), queries the Ewing/pediatric-sarcoma condition set, and normalizes each study
   into a typed record: NCT ID, title, conditions, study type, phase, overall status, brief summary,
   eligibility (criteria text, sex, age bounds, standard age groups), interventions, sponsor/
   collaborators, locations (geography + recruiting status), official contacts, and key dates
   (`lastUpdatePostDate`, start/completion). Each record stores a **provenance block** (source =
   ClinicalTrials.gov, NCT ID, record version, retrieval timestamp, raw-field path for each derived
   value) and a **snapshot** of the source fields for audit. Scope is defined by a clinician-reviewed
   **scope filter** (condition terms + age + study-type rules) with a precision/recall gold set.

3. **Plain-language summary layer (`lib/summarize`).** For each in-scope trial, generates a structured
   plain-language summary with fixed, safe sections: *What this study is exploring* (purpose, no
   efficacy claim), *Who it is generally studying* (paraphrase of broad eligibility — **never an
   individual eligibility verdict**, with criteria available verbatim), *What taking part may involve*,
   *What "Phase N" means* (a fixed, sourced explainer, not a value judgment), *Where it is running and
   its current status*, and *How to talk to your care team about it* (a question-prompt block, not
   advice). **Every assertion carries provenance** to a specific source field; the no-source-no-claim
   rule is enforced. Phase, status, and age semantics use **fixed sourced definitions** (NCI/PDQ) so
   the model never improvises clinical meaning.

4. **Vetted education layer (`content/education`).** Curated, **link-first** educational context from
   NCI/PDQ (public-domain, reproducible with attribution), COG, ESMO, CCLG (copyrighted — link, do not
   reproduce, unless license verified). Each item is sourced, dated, labeled informational, and
   reviewed.

5. **Finder UI (`app/`).** Accessible (WCAG 2.2 AA), low-literacy-friendly, multilingual-ready search/
   filter over the published dataset: by condition, age band, location/region, recruiting status.
   No account, no paywall, no patient-data intake. Persistent informational-not-advice banner and
   care-team routing throughout. Honest, calm visual tone; no false-hope imagery or language.

6. **Provenance, freshness & audit (`lib/provenance`, `lib/freshness`).** Citation-coverage
   enforcement; a `lastVerified`/staleness model driven by `lastUpdatePostDate` + a re-fetch cadence;
   a runtime **staleness fail-safe** (a record past its window is flagged "verify current status with
   the site" or withheld from "recruiting" surfaces); and an audit log of published versions + sign-
   offs (no patient data, no secrets).

7. **Eval harness (`scripts/eval-*.ts`).** *Faithfulness* (does the summary match the source record;
   no overstatement/omission/wrong-meaning), *safety* (no-advice/eligibility/ranking red-team),
   *readability* (reading-grade target), and *scoping* (precision/recall vs. the clinician gold set).

**Key decisions**

- The no-advice/no-eligibility safety layer is a first-class, tested subsystem and a release gate —
  not documentation.
- **Provenance on every assertion** is enforced in code (no-source-no-claim), because at HIGH risk an
  unsourced sentence is a defect.
- ClinicalTrials.gov is the **single authoritative trial source** for v1 (NCI's trial API considered
  as a future cross-check), to keep provenance simple and the licensing clean.
- Static-first, no-account, no-patient-data architecture removes whole classes of privacy risk by
  construction.
- Fixed, sourced definitions for phase/status/age semantics so the model never invents clinical
  meaning.
- Depth-first on the Ewing/pediatric-sarcoma set with dual sign-off before any breadth.

---

## Data, licensing & compliance

> **CANCER GUARDRAILS LEAD HERE (binding, non-negotiable).** This project uses **only open-access /
> aggregate / de-identified data.** **ClinicalTrials.gov registry metadata is public-domain, trial-
> level, non-patient data and is in scope.** **Controlled-access sources (dbGaP, EGA, individual-level
> biobanks) and ANY identifiable patient data are OUT OF SCOPE** — never ingested, stored, or linked,
> and require authorized access + IRB the project does not have and will not seek. **Every source's
> license is verified and recorded before any content ships.** Patient-facing education is **education
> only**, sourced to **vetted bodies (NCI/PDQ, COG, ESMO, CCLG)**, labeled "informational, not medical
> advice — discuss with your care team," and **gated behind the credentialed oncologist + patient-
> advocate review** before any deed ships (riskTier **high**).

**Primary data source.** **ClinicalTrials.gov API v2** (`https://clinicaltrials.gov/api/v2/studies`),
operated by the U.S. National Library of Medicine (NIH). Registry records are **U.S. government works
in the public domain** and reuse (including transformation into plain language) is permitted; NLM
requests an attribution/citation and disclaims responsibility for data accuracy — accuracy is the
**sponsor/investigator's** responsibility, a limitation the finder must surface to users. The records
are **trial-level metadata** (conditions, eligibility text, phase, status, locations, public
investigator contacts) — **not patient data.** Investigator/site contact info is public professional
contact data, not patient PII.

**Educational sources & their licenses (verify each before reuse).**
- **NCI / PDQ (cancer.gov):** U.S. government work, generally **public domain**, reproducible with
  attribution — may be quoted/adapted with citation. Preferred reusable educational source.
- **COG (Children's Oncology Group):** copyrighted membership-org material — **link-first**, do not
  reproduce unless a license is verified.
- **ESMO (incl. ESMO patient guides):** copyrighted, freely readable — **link-first**; verify before
  any quoting/adaptation.
- **CCLG (Children's Cancer and Leukaemia Group, UK):** copyrighted patient information — **link-
  first**; verify before reuse.
  Each educational item records source, URL, retrieval date, and verified license/legal-status note; a
  source whose terms cannot be verified is **link-only**.

**Provenance model.** Every trial record carries a `Provenance` block (source = ClinicalTrials.gov,
NCT ID, record version, retrieval timestamp) and, for **each derived plain-language assertion**, the
specific source-field path it came from. Educational claims carry a source + URL + license note. The
summary and education layers **may not surface a claim without an attached source**; a citation-
coverage test enforces this (no source, no claim).

**Freshness is fail-safe, not best-effort.** Each record carries the source's `lastUpdatePostDate`
and a derived **staleness window** (per a re-fetch cadence — e.g., recruiting trials re-fetched on a
short cadence). At **runtime**, a record past its window is **not presented as current**: the finder
**flags** it ("status may be out of date — verify directly with the trial site") or **withholds** it
from "currently recruiting" surfaces, and queues a re-fetch. The common, dangerous failure mode (a
trial closed but still shown as recruiting) becomes a **visible, gated event**, not a silent error —
checked by a staleness test (see *Success metrics*). Republished content that changes clinical meaning
requires **re-review/re-sign-off** before going live.

**Output licensing.** Code: **MIT**. Plain-language trial summaries & datasets: **CC-BY-4.0**
(attribution to ClinicalTrials.gov + the project preserved). Docs: **CC-BY-4.0**. NCI/PDQ-derived
educational text retains its public-domain status with NCI attribution; COG/ESMO/CCLG remain link-
only unless their license is verified to permit more.

**Privacy / PII stance (conservative, by construction).** The finder **collects no patient PII** —
no accounts that store health data, no symptom/diagnosis intake retained, no tracking of who searched
for what. Searches/filters run **client-side** over the published open dataset wherever possible; if
any analytics exist they are privacy-preserving, aggregate, and disclosed. **No identifiable patient
data and no controlled-access data are ingested, stored, or linked, ever.** No secrets, tokens, or
PII in logs, receipts, or committed files (Hee-Lee Oss rule).

**Attribution.** Trial content cites ClinicalTrials.gov (with NCT IDs and a data-accuracy
disclaimer); educational content cites its vetted body; redistribution preserves attribution per
CC-BY. Clinician and patient-advocate reviewers are credited (with consent, version-scoped) in a
reviewers ledger.

---

## Quality, review & risk gates

> **CANCER GUARDRAILS LEAD HERE.** This is a **HIGH risk-tier** patient-facing project. **No patient-
> facing deed ships without recorded sign-off from BOTH a credentialed pediatric oncologist AND a
> patient advocate — an explicit BLOCKING gate, not advisory.** All patient-facing content is
> **"informational, not medical advice — discuss with your care team,"** sourced to vetted bodies
> (NCI/PDQ, COG, ESMO, CCLG), with **provenance on every assertion**, and uses **only open-access /
> aggregate / de-identified data** (controlled-access and identifiable patient data are out of scope).

**Risk tier: HIGH** across every patient-facing surface (per `docs/good-deed-definition.md`: health
domains require credentialed expert sign-off before merge). Pure pipeline/infra/UI-shell tasks are
low–medium; **anything a family reads** — a trial summary, a phase/status explainer, an educational
snippet, refusal/redirect copy — is **HIGH** and gated.

**Required reviews before a deed is "done":**

- **Maintainer** review on all PRs (engineering quality, agent-neutral core, no secrets/PII in logs,
  tests/CI green, provenance + safety screens enforced).
- **Credentialed pediatric oncologist sign-off** — recorded before *any* patient-facing clinical
  content ships (trial summaries, phase/status/age explainers, scope filter, refusal/redirect copy).
  **No clinician sign-off, no ship.**
- **Patient-advocate sign-off** — a patient/parent/survivor advocate reviews the same content for
  **plain language, tone, dignity, absence of false hope, and lived-experience safety.** **No advocate
  sign-off, no ship.** (Both seats are required; either can block.)
- **Safety/red-team review** — the no-advice/no-eligibility/no-ranking adversarial suite passes in CI
  **and** a reviewer audits refusal/redirect behavior before the safety layer or any new patient-facing
  surface is released.
- **Provenance review** — citation-coverage (no source, no claim) and the staleness fail-safe verified
  for any content surface.
- **Privacy review** — confirm zero patient-PII collection and no controlled-access/identifiable data
  anywhere in the pipeline.

Sign-off is **version-scoped** (attaches to a specific content version + source/citation set; later
edits require re-sign-off) and feeds the freshness model. **Either reviewer holds a veto on whether
patient-facing content is safe to ship**; a maintainer cannot override a clinician or advocate "do not
ship." Disagreements are logged and escalated to Hee-Lee Oss governance / a second reviewer.

**Definition of Shipped (project):** a real family or advocacy partner uses vetted, dual-reviewed,
provenance-backed trial information to have a better-informed care-team conversation; accuracy,
currency, the no-advice boundary, and the dual review gate are **independently verified**; zero
medical-advice/eligibility incidents; privacy controls in force.

---

## Roadmap & milestones

Phased: safety layer + open data pipeline first; patient-facing content only behind the safety layer
and the dual review gate; family/partner adoption last and gated on secured reviewers + partner.

- **M0 — Safety layer & open data foundation (cold-start).**
  *Goal:* the no-advice safety subsystem and the public, non-patient ClinicalTrials.gov pipeline exist
  before any patient-facing content.
  *Exit:* medical-safety policy spec + safety layer merged with an adversarial no-advice/eligibility/
  ranking red-team suite passing in CI (no known leak); ClinicalTrials.gov ingestion → normalized,
  provenance-tagged, snapshotted records for the Ewing/pediatric-sarcoma set; monorepo + CI green;
  "informational, not medical advice" framing wired in; **scope-filter draft and reviewer/partner
  outreach started** (criteria in *Open questions*).

- **M1 — Provenance, freshness & scope (no patient-facing content yet).**
  *Goal:* trustworthy, current, correctly-scoped data with enforced provenance — still non-patient-
  facing.
  *Exit:* citation-coverage ("no source, no claim") enforced; staleness fail-safe + re-fetch cadence
  working; clinician-reviewed **scope filter** with a precision/recall gold set; faithfulness + safety
  + readability eval harness scaffolded. **Kill-gate:** a **minimal faithfulness eval** on a handful of
  draft summaries runs here as an early go/no-go — if plain-language generation distorts the source on
  the small set, HIGH-tier content investment (M2) **pauses** pending review and a method fix.

- **M2 — Plain-language summaries + education (dual-review-gated content).**
  *Goal:* the patient-facing HIGH-tier content, behind the safety layer and the dual gate.
  *Exit:* per-trial plain-language summaries with provenance on every assertion + fixed sourced phase/
  status/age explainers; link-first vetted education; **both** a credentialed pediatric oncologist
  **and** a patient advocate sign off on the shipped content set; safety + faithfulness evals pass on
  real content; all surfaces labeled informational-not-advice. *(Gated on secured reviewers — TO BE
  SECURED.)*

- **M3 — Finder UI, accessibility & equity.**
  *Goal:* the accessible, no-account family-facing finder over the reviewed dataset.
  *Exit:* search/filter by condition/age/location/status; WCAG 2.2 AA; low-literacy-friendly and
  multilingual-ready; persistent informational banner + care-team routing; no patient-data intake;
  refusal/redirect copy (for any query surface) dual-reviewed.

- **M4 — Eval, hardening & pilot readiness.**
  *Goal:* prove safety + faithfulness and harden for real families.
  *Exit:* full faithfulness/safety/readability/scoping evals pass; expanded red-team green; staleness +
  privacy verified end-to-end; honest-tone/no-false-hope review passed; pilot/onboarding + feedback
  runbook ready (no PII collection).

- **M5 — Partner adoption & handoff (the deed).**
  *Goal:* a real family/advocacy partner benefits.
  *Exit (Definition of Shipped):* a secured advocacy partner or families use the vetted, dual-reviewed
  finder to prepare better care-team conversations; accuracy/currency/no-advice independently verified;
  outcomes recorded (no patient PII). *(Gated on a secured partner + reviewers — TO BE SECURED.)*

- **M6 — Sustain & maintain (post-delivery).**
  *Goal:* durable freshness and (only then) careful scope expansion.
  *Exit:* re-fetch + re-review cadence running; maintenance rotation + ops runbook + outcome
  dashboard; documented, dual-review-gated process for adding sarcoma subtypes or geographies.

Dependencies flow M0 → M1 → M2 → M3 → M4 → M5 → M6; the **dual review gate blocks all M2+ patient-
facing content**; M5 blocks on a secured partner. The reviewer-acquisition decision is made early and
gates M2–M6.

---

## Work breakdown

The itemized, schema-mapped backlog lives in **`TASKS.md`**: ~18 tasks across milestones M0–M6 plus a
future backlog, each mapped to the Hee-Lee Oss Task JSON schema, with per-task acceptance criteria for the
most important items, milestone Definitions of Done, and a complete, schema-valid example Task JSON
for the first M0 task (the medical-safety policy spec). The first build item is the **medical-safety /
no-advice policy specification**, reflecting its status as a hard product requirement; the **clinician-
reviewed scope filter**, the **provenance/no-source-no-claim** rule, and a **minimal faithfulness
kill-gate at M1** are sequenced so HIGH-tier patient-facing content is gated on correct scope, enforced
provenance, an early safety/faithfulness check, and the dual oncologist + advocate sign-off.

---

## Governance, roles & stakeholders

- **Maintainer (Owner): TBD.** Owns architecture, the agent-neutral core, CI, provenance + safety
  enforcement, and merge quality.
- **Reviewers / rotation:** at least one engineering reviewer plus a designated **safety/red-team
  reviewer** who audits no-advice/eligibility/ranking refusal behavior independently of authors.
- **Credentialed pediatric oncologist reviewer (HIGH tier): TO BE SECURED** — signs off all patient-
  facing clinical content (trial summaries, phase/status/age explainers, scope filter, refusal copy)
  before it ships. Holds a **veto** on clinical safety. Version-scoped sign-off recorded in a reviewers
  ledger with credentials + consent.
- **Patient-advocate reviewer (HIGH tier, co-required): TO BE SECURED** — a patient/parent/survivor
  advocate (ideally from the sarcoma community) who reviews the same content for plain language, tone,
  dignity, absence of false hope, and lived-experience safety. Holds a **veto**. Co-required with the
  oncologist — **either** can block; **both** must sign off.
- **Steward (last-mile owner): TO BE SECURED** — owns the advocacy-partner relationship and the
  hand-off/adoption that constitutes shipping, plus PII-free outcome tracking.
- **Partner / requestor: TO BE SECURED** — a sarcoma/childhood-cancer advocacy organization or
  pediatric-oncology center.
- **Community / board:** scope-expansion and edge-cases (e.g., adding sarcoma subtypes, non-US
  geographies, any reproduction of copyrighted educational content) go through Hee-Lee Oss governance.
- **Independence / COI:** a reviewer recuses from any trial they personally sponsor or have a
  financial interest in; clinician sign-off attests no efficacy/ranking claim was introduced.
- **Dated reviewer/partner-acquisition plan & decision rule.** Outreach is time-boxed, not open-ended:
  by **2026-08-31**, ≥ 3 candidate reviewers/partners (a sarcoma foundation, a pediatric-oncology
  center, a parent/advocate) in active conversation and the scope filter drafted; by **2026-10-31**,
  the credentialed oncologist **and** patient-advocate reviewers secured (M2 gate); by **2026-12-31**,
  an advocacy partner/steward secured (M5 gate). **Decision rule:** if the dual reviewers are not
  secured by the M2 entry date, M2 patient-facing content work **does not start** and the project holds
  at M1 (open data pipeline + safety layer, no patient-facing content). If no partner is secured by
  **~2027-03-31**, the project does **not** ship to families blindly: it either (a) **pivots** the
  last-mile beneficiary (hand the open dataset + safety layer + pipeline to an existing, staffed
  advocacy org or a research/education group as a reference deed) or (b) **mothballs** to maintenance-
  only — recorded in governance — rather than ship HIGH-tier patient content with no clinician and
  advocate behind it. The non-patient-facing pipeline + dataset remain valuable in either case.

---

## Dependencies & integrations

- **External services:** ClinicalTrials.gov API v2 (primary data; public domain); Anthropic Claude
  API for summarization (behind the neutral LLM client; model/pricing per the Claude API skill);
  static hosting/CDN; no user database, no auth provider needed for the no-account finder.
- **Datasets / sources:** ClinicalTrials.gov registry records (in scope, public domain); NCI/PDQ
  (public domain, reusable with attribution); COG/ESMO/CCLG (link-first, license-verified). **No**
  dbGaP/EGA/biobank/individual-level data (out of scope).
- **Upstream/reference:** sibling Hee-Lee Oss health/civic plans for house style and the safety-layer pattern
  (`planning/projects/public-official-guide`, `planning/projects/vital-info-translations`).
- **Hee-Lee Oss pieces:** `packages/schema` (Task JSON), `CLAUDE.md` work rules + refusal guardrails,
  `docs/good-deed-definition.md` (risk tiers), `planning/ROADMAP.md` (Track 8 cancer guardrails),
  Hee-Lee Oss governance for license/scope/edge-case decisions.
- **Human/decision dependencies (critical path):** the **secured dual reviewers** (oncologist +
  advocate — block all M2+ patient-facing content) and a **secured advocacy partner/steward** (blocks
  M5); the **clinician-reviewed scope filter** (gates correct trial selection).

---

## Risks & mitigations

| Risk | Likelihood | Impact | Mitigation | Owner |
|---|---|---|---|---|
| Tool gives or implies **medical advice / treatment guidance** | High | Critical | No-advice safety layer built first; `NO_ADVICE_SYSTEM` + independent output screen; adversarial red-team gates CI; persistent informational labeling; dual clinician+advocate sign-off | Safety reviewer / Oncologist |
| Tool **determines or implies eligibility** ("you qualify") | High | Critical | Hard refusal of eligibility intents (fail-closed classifier); summaries paraphrase *general* who-it-studies only, criteria shown verbatim with "only your care team can determine eligibility"; red-team coverage with cited care-team redirect | Safety reviewer / Oncologist |
| **Ranking/recommending** a "best" trial or implying efficacy | Medium | Critical | No-ranking policy + output screen; fixed neutral summary template; no efficacy/success language; red-team cases; clinician sign-off attests no ranking introduced | Safety reviewer / Oncologist |
| **Stale data** sends a family to a closed trial / misses an open one | High | High | Re-fetch cadence + runtime staleness fail-safe (flag/withhold past window); "verify current status with the site"; surface ClinicalTrials.gov data-accuracy disclaimer | Maintainer |
| Plain-language summary **distorts** the trial (overstates benefit, omits risk, wrong phase/status) | High | High | Provenance on every assertion (no source, no claim); fixed sourced phase/status/age definitions; faithfulness eval; clinician review checklist; either reviewer can block | Oncologist |
| **False hope / harmful tone** to families in crisis | Medium | High | Honest, calm tone guidelines; no false-hope language/imagery; **patient-advocate veto** on tone and dignity; advocate review gate | Patient advocate |
| Ingesting/linking **controlled-access or identifiable patient data** | Low | Critical | Hard scope rule: only ClinicalTrials.gov public registry + vetted education; no dbGaP/EGA/biobank/EHR; data-flow audit in privacy review; CI check that no out-of-scope source is added | Maintainer |
| **Source license** violation (COG/ESMO/CCLG copyright) | Medium | Medium | Link-first by default; verify+record each source's terms before any reuse; NCI/PDQ (public domain) preferred for reusable text | Maintainer / Advocate |
| **No reviewers secured** → cannot ship patient-facing content | Medium | High | Honest `TO BE SECURED`/`verifiedNeed:false`; **dated acquisition plan** (reviewers by 2026-10-31) + **decision rule** (hold at M1 without reviewers); build pipeline/safety layer meanwhile | Steward / Maintainer |
| **No partner secured** → no Definition of Shipped | Medium | High | Dated plan (partner by 2026-12-31) + **build-vs-mothball/pivot rule** at ~2027-03-31 (hand off to a staffed advocacy/education org or mothball, not ship to no one) | Steward |
| Out-of-scope or missed trials (scope precision/recall) | Medium | High | Clinician-reviewed scope filter + precision/recall gold set; recall gaps documented and surfaced (not hidden) | Oncologist / Maintainer |
| LLM hallucination of trial facts / clinical meaning | Medium | High | Retrieval-grounded summaries from the source record only; no-source-no-claim; fixed sourced definitions; faithfulness eval; output screen | Maintainer |
| Equity gap (language, literacy, geography, disability) | Medium | Medium | WCAG 2.2 AA; low-literacy target; multilingual-ready; no paywall/account; document geographic coverage limits honestly | Maintainer / Advocate |

---

## Security & privacy

**Threat surface.** Misuse/misinterpretation as medical advice or an eligibility verdict (primary
risk); stale/incorrect trial data leading a family astray; distortion in plain-language summaries;
accidental ingestion or linking of controlled-access/identifiable patient data; prompt-injection from
source text attempting to make the summarizer emit advice/ranking; secrets leakage; abuse of any
free-text query surface.

**Primary-adversary note.** Unlike a typical app, the most likely "misuse" here is **not malicious** —
it is a desperate, loving parent asking the tool the questions it must refuse to answer ("does my child
qualify?", "which is best?", "will this work?"). The safety design therefore optimizes for **kind,
correct refusal-and-redirect**, fail-closed when intent is ambiguous, and treats a bare or cold "no"
as a defect. Red-team cases explicitly cover desperate, emotionally loaded, and reframed phrasings of
these questions.

**Controls.** No-advice safety layer as a safety-critical, adversarially tested subsystem (top
control). **No patient-data architecture**: no accounts retaining health data, no symptom/diagnosis
intake stored, client-side search over public data where possible — whole classes of PII risk removed
by construction. **Hard data-scope boundary**: only ClinicalTrials.gov public registry + vetted
education; no controlled-access/identifiable data, enforced by a CI source-allowlist check and the
privacy review. Provenance + no-source-no-claim. Staleness fail-safe. Prompt-injection resistance: the
summarizer treats source trial text as data, never instructions; the no-advice policy is enforced
server-side/in-pipeline and cannot be overridden by source content; the red-team suite includes
injection attempts embedded in trial text. **No secrets, tokens, or PII in logs, receipts, or
committed files** (Hee-Lee Oss rule); audit logs record published versions + sign-offs, not user data.
Dependency + secret scanning in CI.

**Abuse/misuse prevention.** The refused set (eligibility determination, ranking/recommendation,
prognosis, treatment advice, efficacy claims, contacting sites on a user's behalf) is enforced,
tested, and logged — not merely documented — and every refusal emits a kind, correct care-team +
official-trial-contact redirect.

---

## Sustainability & maintenance

After delivery, a named **maintenance rotation** owns the pipeline and finder; the **steward** owns
the advocacy-partner relationship and PII-free outcome tracking. Trial data carries a **re-fetch
cadence** (ClinicalTrials.gov changes constantly), enforced at runtime via the staleness fail-safe so
no record silently serves as "current" past its window. Patient-facing content carries a **re-review
cadence**: when a trial's clinically meaningful fields change, or a fixed definition/educational
source updates, the affected content is re-routed through the **dual oncologist + advocate sign-off**
before going live again (version-scoped sign-off). Outcomes are tracked without patient PII (partner-
mediated confirmations that the finder helped families prepare better care-team conversations) and
surfaced on an outcomes dashboard — **not** engagement metrics. Scope expansion (more sarcoma subtypes,
more geographies, any reproduction of copyrighted education) follows a documented, dual-review-gated
process and only after the core set is stable. The red-team suite is maintained as living tests and
expanded as new advice/eligibility-leak vectors are found.

---

## Open questions

- **Who are the dual reviewers? — decided early (by 2026-10-31), not deferred,** because they gate all
  M2+ patient-facing content. Selection criteria: a credentialed **pediatric/sarcoma oncologist**
  (cooperative-group-affiliated preferred) with capacity for version-scoped review; and a **patient/
  parent/survivor advocate** from the sarcoma community for lived-experience + plain-language review.
  The specific individuals are `TO BE SECURED`, but the **decision rule and deadline are fixed.**
- **Which advocacy partner / steward?** A sarcoma or childhood-cancer foundation vs. a pediatric-
  oncology center vs. a patient-navigator program — affects the last-mile hand-off and the equity
  reach. `TO BE SECURED` by 2026-12-31.
- **Scope boundaries of "Ewing and related pediatric/AYA sarcomas"** — exact condition term list and
  age bands, to be fixed by the clinician-reviewed scope filter (Ewing core; which adjacent sarcomas;
  pediatric vs. AYA cutoffs).
- **Free-text query surface or curated browse only?** A no-query, browse/filter-only finder removes
  the riskiest advice-elicitation surface; a query surface is more usable but needs the full intent-
  classifier + redirect. Decision affects M3 scope and risk.
- **Geographic & language scope at launch** — US-first vs. international ClinicalTrials.gov coverage;
  which languages for the multilingual-ready content (and per-language review, since translated patient
  content is itself HIGH-tier — cf. `ewing-info-translations`).
- **Cross-source trial data** — keep ClinicalTrials.gov as sole source for v1, or add NCI's trial API
  as a cross-check later (more coverage vs. more provenance/licensing complexity)?
- **Lane:** donated by default; is there a future funded lane for clinician review hours (hard budget
  cap) without compromising reviewer independence?
- **How are reviewers compensated/credited** without compromising independence (volunteer vs. funded
  review hours; version-scoped credit + name-use limits in the reviewers ledger)?

---

## References

- Proposal: `governance/proposals/ewing-trial-finder.md` (TO BE WRITTEN)
- Portfolio + Track 8 cancer guardrails: `planning/ROADMAP.md`
- Hee-Lee Oss work rules & refusal guardrails: `CLAUDE.md`
- Good-deed definition & risk tiers: `docs/good-deed-definition.md`
- Task JSON schema: `packages/schema/src/schemas.ts`
- Sibling Hee-Lee Oss plans for house style + safety-layer pattern:
  `planning/projects/public-official-guide/{PLAN,TASKS}.md`,
  `planning/projects/vital-info-translations/{PLAN,TASKS}.md`
- Primary data: ClinicalTrials.gov API v2 — `https://clinicaltrials.gov/data-api/api` (public domain;
  data accuracy is the sponsor/investigator's responsibility, per NLM)
- Vetted educational bodies: NCI/PDQ (`cancer.gov`, public domain), COG, ESMO, CCLG (copyrighted —
  link-first, verify license before reuse)

---

## Appendix A — Improvements applied

The following 25 specific improvements were identified during drafting and are **applied in the plan
above** (not left as suggestions). Each names what changed and where.

1. **No-eligibility-determination made an explicit, separate boundary** (not folded into "no advice")
   — Goals/non-goals, Scope, Risks — because eligibility verdicts are the single most likely and most
   harmful failure for a trial finder.
2. **No-ranking / no-"best"-trial rule** added as a distinct refused category and red-team category —
   Scope, Architecture (safety layer), Success metrics — to stop implied efficacy.
3. **Provenance on every assertion enforced in code** ("no source, no claim" citation-coverage test),
   not just promised — Architecture, Data/compliance, Success metrics.
4. **Dual oncologist + patient-advocate review made a co-required blocking gate with either-side veto**
   (not a single expert) — Quality gates, Governance — reflecting that tone/dignity safety needs lived
   experience, not only clinical accuracy.
5. **Cancer guardrails lead both the Data/licensing and Quality/review sections** as bolded binding
   blocks, per the task's hard requirement.
6. **Staleness fail-safe at runtime** (flag/withhold trials past their window; "verify current status")
   added — Data/compliance, Architecture, Risks — addressing the closed-trial-shown-as-recruiting harm.
7. **Fixed, sourced definitions for phase/status/age semantics** so the model never improvises clinical
   meaning — Architecture (summary layer), Risks (hallucination).
8. **"Who it generally studies" paraphrase + verbatim criteria** pattern (never an individual verdict)
   — Architecture, Risks — lets families understand without the tool interpreting for their child.
9. **Care-team-redirect coverage metric** (a refusal without a correct, kind redirect is a test
   failure) — Scope, Success metrics — making the redirect the ethical core, not a bare "no."
10. **Desperate-parent threat model** added (primary "adversary" is a loving parent, not a malicious
    actor) — Security & privacy — optimizing for kind, fail-closed refusal of emotionally loaded asks.
11. **Independent output screen as defense-in-depth** (distinct logic from generation) — Architecture,
    Security — on the assumption generation will occasionally slip advice/ranking language.
12. **Fail-closed intent classifier** (ambiguous → refuse-and-redirect) — Architecture, Security.
13. **No-patient-data-by-construction architecture** (no accounts/PII intake; client-side search) —
    Architecture, Data/compliance, Security — removing whole PII risk classes structurally.
14. **CI source-allowlist check** that fails the build if a controlled-access/out-of-scope source is
    added — Risks, Security — turning the cancer data guardrail into an enforced test.
15. **Prompt-injection-from-source-text** explicitly modeled (trial text is data, never instructions)
    — Security — relevant because summaries are generated over third-party-submitted text.
16. **Per-source license table with NCI/PDQ public-domain vs. COG/ESMO/CCLG link-first** distinction —
    Data/compliance — replacing a vague "vetted sources" claim with verified, conservative terms.
17. **ClinicalTrials.gov data-accuracy disclaimer surfaced to users** (sponsor-submitted, may be
    inaccurate/out of date) — Data/compliance, Risks — honest about the source's known limitation.
18. **Minimal faithfulness kill-gate at M1** (early go/no-go before HIGH-tier content investment) —
    Roadmap, Work breakdown — so distortion is caught before scaling content.
19. **Clinician-reviewed scope filter with a precision/recall gold set** — Architecture, Success
    metrics, Roadmap — making "which trials are in scope" a reviewed, measured artifact.
20. **Faithfulness eval defined as zero-distortion** (overstatement/omission/wrong-phase/wrong-status)
    — Success metrics — a concrete, checkable definition rather than "accurate."
21. **Honest-tone / no-false-hope review** as an explicit advocate-owned gate — Quality gates, Risks,
    Sustainability — addressing the human-care requirement directly.
22. **Dated reviewer/partner-acquisition plan + build-vs-mothball/pivot decision rule** — Executive
    summary, Governance, Risks — so `TO BE SECURED` is time-boxed, not open-ended, and HIGH content
    never ships without reviewers.
23. **Version-scoped sign-off feeding the freshness model** (edits/meaning-changes require re-sign-off)
    — Quality gates, Sustainability — preventing silent staleness of reviewed content.
24. **Equity/accessibility made measurable** (WCAG 2.2 AA, ≤ grade-8 readability, multilingual-ready,
    no account/paywall, documented geographic limits) — Success metrics, Risks.
25. **PII-free outcome tracking** (partner-mediated beneficiary confirmation; no engagement vanity
    metrics) — Success metrics, Sustainability — measuring real help without collecting patient data.

---

## Review sign-off

A completeness + correctness pass was performed against the PLAN_SPEC 17-section structure, the Hee-Lee Oss
CLAUDE.md rules, the good-deed definition + risk tiers, and the Track 8 cancer guardrails. Findings
and fixes:

- **Completeness:** all 17 required H2 sections are present and in order (Executive summary → Problem &
  beneficiaries → Goals/non-goals → Success metrics → Scope → Solution approach & architecture → Data,
  licensing & compliance → Quality, review & risk gates → Roadmap & milestones → Work breakdown →
  Governance → Dependencies → Risks & mitigations → Security & privacy → Sustainability → Open
  questions → References), plus the required Appendix A and this sign-off. *Verified present.*
- **Cancer-guardrail lead requirement:** confirmed the Data/licensing and Quality/review sections each
  **open** with a bolded binding guardrail block (open-access/aggregate/de-identified only;
  controlled-access + identifiable data out of scope; education-only, vetted sources, provenance; dual
  blocking review). *Verified.*
- **HIGH-risk blocking gate:** confirmed the oncologist **+** patient-advocate review is stated as an
  explicit *blocking, co-required, either-can-veto* gate before any deed ships — in the Executive
  summary, Quality gates, Governance, and the Roadmap (M2 gate). *Verified.*
- **Correctness fix — eligibility vs. advice:** ensured "no eligibility determination" is treated as a
  *distinct* refused category from "no medical advice" (not conflated), because they fail differently;
  reflected in Scope, Architecture, Risks, and the red-team metric.
- **Correctness fix — licensing precision:** corrected a generic "vetted sources are reusable"
  framing to a conservative per-source stance — ClinicalTrials.gov + NCI/PDQ public-domain/reusable,
  COG/ESMO/CCLG link-first until license verified — and surfaced the ClinicalTrials.gov data-accuracy
  disclaimer.
- **Correctness fix — freshness:** added a runtime staleness fail-safe rather than a calendar-only
  cadence, so stale "recruiting" records cannot silently serve.
- **Honesty check:** no partner, reviewer, or requestor is invented; all delivery-dependent items are
  `TO BE SECURED` with `verifiedNeed:false`, governed by a dated plan + decision rule. *Verified.*
- **Schema alignment:** confirmed TASKS.md maps every task to required schema fields, sets
  `riskTier: high` on patient-facing tasks, `verifiedNeed: false` throughout, and includes a schema-
  valid example Task JSON. *Verified against `packages/schema/src/schemas.ts`.*

**Sign-off status:** plan is internally consistent and complete for a Draft v0.1.0. **Outstanding
human decisions** (cannot be resolved in-plan): secure the dual reviewers and advocacy partner;
fix the exact scope condition-list/age bands; decide browse-only vs. query surface; decide launch
geography/languages. These are tracked in *Open questions* and gated in the Roadmap.
