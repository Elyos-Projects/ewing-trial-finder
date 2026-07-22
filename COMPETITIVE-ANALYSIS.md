# Ewing-Trial-Finder — Competitive & Improvement Analysis

> Analyst review of `PLAN.md` (Draft v0.1.0, 2026-06-28). Scope: a plain-language, open,
> non-commercial finder/explainer for Ewing sarcoma & pediatric/AYA-sarcoma clinical trials built on
> ClinicalTrials.gov (with WHO ICTRP / EU CTIS where open). HIGH risk, patient-facing, informational
> only — not medical advice, not eligibility determination. Web-grounded with cited sources.

---

## 1. Correctness & completeness review of PLAN.md

The plan is unusually strong for a Draft v0.1.0: the no-advice/no-eligibility boundary is engineered
(generation charter + independent output screen + fail-closed intent classifier), provenance is
enforced in code, the staleness fail-safe is real, the dual oncologist+advocate gate is a blocking
veto, and the cancer guardrails lead the compliance sections. The honesty about `TO BE SECURED`
reviewers with a dated decision rule is exemplary. The following are concrete gaps, errors, and weak
spots.

**1.1 The eligibility-vs-information boundary is well-stated but under-specified at the seam.** The
plan correctly separates "no eligibility determination" from "no medical advice" and uses a "who it
generally studies (paraphrase) + criteria verbatim" pattern. The unresolved risk is that *even
neutral paraphrase of inclusion/exclusion criteria can read as an implicit eligibility signal* to a
desperate parent (e.g., "studies children 2–18 with relapsed Ewing" → parent concludes "my 19-year-old
doesn't qualify"). The plan needs an explicit rule that age/biomarker/stage criteria are presented as
*facts about the trial*, never second-personed ("you/your child"), and that the faithfulness eval
includes an "implicit eligibility inference" failure category, not just distortion. Also missing: a
defined behavior when a trial's criteria are *themselves* ambiguous or contradictory in the source —
the summarizer must surface "ask the site," not resolve it.

**1.2 Data freshness/accuracy — the plan's biggest external risk, and the literature is worse than the
plan assumes.** Peer-reviewed audits find ClinicalTrials.gov recruitment status is frequently wrong:
in one cross-sectional analysis, **only 53% (74/146) of trials listed as recruiting confirmed they were
still recruiting when contacted directly**, and **24% (104/437) of "open" trials listed a completion
date already in the past**; median delay between study completion and a registry status update was
**141 days, with >1 year for 29%** ([PMC5652524](https://pmc.ncbi.nlm.nih.gov/articles/PMC5652524/),
[PubMed 29025842](https://pubmed.ncbi.nlm.nih.gov/29025842/)). NLM itself disclaims accuracy — data
correctness is the *sponsor/investigator's* responsibility. Implication: the plan's `lastUpdatePostDate`
staleness window is necessary but **not sufficient**, because a record can be both recently *updated*
and *wrong* about recruitment. The plan should (a) treat "recruiting" as inherently low-trust and
*always* pair it with "confirm directly with the site" regardless of staleness window; (b) consider
surfacing `lastUpdatePostDate` AND the primary/overall completion dates so a past completion date with
"recruiting" status is auto-flagged as internally inconsistent; (c) not promise families currency the
source cannot deliver. This nuance is missing from the metrics ("0 trials shown as recruiting past
staleness window" does not catch the 47% recently-updated-but-wrong case).

**1.3 Geographic / contact-info accuracy.** The plan ingests locations + site recruiting status + public
contacts but does not address that *per-site* recruiting status is even less reliable than overall
status, that contacts (named investigators, phone, email) go stale and bounce, and that a parent
emailing a closed site gets silence at the worst moment. Add: label site-level contact as
"public listing, may be out of date," prefer routing to the trial's central contact + the care team,
and never imply the family should cold-contact a site instead of going through their oncologist.

**1.4 Safeguarding against false hope and predatory / unproven "trials" — present in spirit, weak in
mechanism.** The plan handles false-hope *tone* (advocate veto) well but has **no explicit filter for
predatory or pseudo-trials**. This is a real, documented vector: bad-actor clinics list unproven
interventions on government registries precisely as "tokens of scientific legitimacy" to lend
credibility to pay-to-participate stem-cell/"immunotherapy" schemes targeting terminally ill cancer
patients ([City of Hope](https://www.cityofhope.org/hope-matters-blog/stem-cell-tourism),
[ISSCR/NYSCF](https://www.nyscf.org/resources/unproven-stem-cell-therapies-experts-discuss-how-to-protect-yourself-from-this-global-health-issue/),
[CIRM](https://blog.cirm.ca.gov/2022/07/20/why-people-seek-out-unproven-and-potentially-unsafe-stem-cell-treatments/)).
A naive ClinicalTrials.gov scope filter *will* surface some of these. The plan needs an explicit
scope/exclusion rule and clinician-reviewed heuristics: flag/exclude trials that charge participants,
lack IRB/oversight markers, are non-interventional "patient registries" masquerading as treatment,
or are sponsored by known unproven-cell clinics — and a "what a legitimate trial looks like / you
should never pay to join a trial" plain-language safety note. This is arguably a missing first-class
requirement at HIGH tier.

**1.5 The blocking expert-review gate is concrete on *policy* but thin on *throughput*.** The dual-gate
is well-governed, but there is no model for review *capacity*: Ewing/AYA-sarcoma scope could be dozens
to a few hundred trials, each needing oncologist + advocate sign-off, plus re-review on every
clinically-meaningful change (status churns constantly). Without a defined review-batching cadence,
sampling strategy for low-change updates, and an SLA, the gate becomes a bottleneck that either stalls
freshness or pressures reviewers to rubber-stamp. Add a tiered re-review policy (full sign-off for new
trials and meaning-changing edits; lightweight reviewer-confirmation for status-only changes) and a
realistic per-trial review-time estimate feeding the partner-acquisition ask.

**1.6 Multilingual / health-literacy.** Plan is "multilingual-ready" and targets ≤ grade 8. Two gaps:
(a) translated patient content is *itself* HIGH-tier and needs per-language clinician+advocate review —
the plan acknowledges this (cf. `ewing-info-translations`) but does not budget reviewer capacity per
language, so "multilingual-ready" risks shipping un-reviewed machine translation; recommend launching
monolingual and treating each language as a gated expansion. (b) Grade-8 may still be too high for a
parent in acute crisis; consider a grade-6 target for the core safety/redirect copy specifically, and
plain-language testing with actual caregivers, not just automated readability scores (which are poor
proxies).

**1.7 Accessibility.** WCAG 2.2 AA is correct and measurable. Missing: stress/trauma-informed UX
(crisis users have degraded reading/working memory), offline/low-bandwidth support (hospital wifi,
rural), and screen-reader testing of the *provenance/citation* affordance specifically (citations are
notorious a11y failure points). Also no mention of cognitive-accessibility review beyond reading level.

**1.8 Liability / legal posture is under-developed for a HIGH-tier patient-facing health tool.** The
plan covers data licensing and privacy thoroughly but barely addresses *the project's own liability*:
no Terms of Use, no explicit "no warranty / informational only" legal notice distinct from the UX
banner, no jurisdictional analysis (FTC health-claims exposure in the US; EU MDR "medical device"
risk if any feature could be read as clinical decision support — note EU regulators scrutinize
software that informs treatment decisions), no governance for incident response if a family is harmed
(misdirected to a closed/predatory trial). Recommend: explicit legal review as a gate item, a
documented stance that the tool is *not* a medical device / not clinical decision support (the
no-eligibility, no-ranking design supports this), and an incident-response runbook.

**1.9 Weak / missing metrics.**
- Staleness metric (§1.2) does not capture recently-updated-but-wrong records; add a "recruiting
  claims paired with verify-with-site prompt = 100%" metric and a periodic ground-truth spot-check.
- "Beneficiary-confirmed usefulness ≥ 5 families" is a fine North Star but has no *harm* counter-metric
  beyond "zero advice incidents"; add an explicit "zero families directed to a predatory/closed trial
  without a flag" outcome and a feedback channel to catch near-misses.
- No metric on review *latency* / content currency (how stale is the *reviewed* content vs. source).
- Scoping precision/recall gold set is good; add a target for predatory/out-of-scope-intervention
  exclusion specifically.

**1.10 Smaller items.** (a) ICTRP/CTIS are named in scope discussion but v1 is ClinicalTrials.gov-only;
the plan should state plainly that non-US/registry-cross-coverage gaps will be *disclosed* to users
(a US-only finder can imply "no trials exist" for a EU family). (b) The "static-first, client-side
search, no-account" architecture is great for privacy but limits any future save/share/notify feature;
acceptable, but note the tradeoff. (c) No mention of how the finder handles a parent searching for a
*specific NCT ID* the care team mentioned — a likely top use case worth designing for explicitly.

---

## 2. Competitive landscape

No existing tool occupies the specific niche (Ewing/pediatric-sarcoma-specific, plain-language, open,
non-commercial, safety-first, *explicitly non-matching*). The adjacent field splits into **authoritative
registries** (comprehensive, clinician-grade, hard to read) and **commercial matching services**
(readable, but for-profit, recruitment-funded, and they *do* the eligibility/recommendation the Hee-Lee Oss
plan refuses to do).

**ClinicalTrials.gov (NLM/NIH).** The source of truth; ~public-domain registry with a rebuilt v2 API
(2024). *Strengths:* authoritative, free, comprehensive, public-domain, good API
([clinicaltrials.gov/data-api](https://clinicaltrials.gov/data-api)). *Weaknesses:* written for
clinicians (dense free-text eligibility criteria), recruitment status frequently stale/wrong (§1.2),
NLM disclaims accuracy, no plain-language layer, no pediatric-sarcoma curation, not health-literacy
friendly ([PMC5652524](https://pmc.ncbi.nlm.nih.gov/articles/PMC5652524/),
[trials journal data-quality](https://trialsjournal.biomedcentral.com/articles/10.1186/s13063-019-3408-2)).

**NCI Clinical Trials Search (cancer.gov).** Cancer-specific search over NCI-supported trials, with
type-ahead by cancer type/subtype/stage/biomarker, print-for-your-doctor output, and a **human
information-specialist phone/chat service** to help families search
([NCI search](https://www.cancer.gov/research/participate/clinical-trials-search),
[help](https://www.cancer.gov/research/participate/clinical-trials-search/help),
[NCI API](https://www.cancer.gov/syndication/api)). *Strengths:* authoritative, cancer-curated, free,
trustworthy, the live human help is a genuine differentiator, has an API. *Weaknesses:* still
clinician-grade reading level, US/NCI-centric, not pediatric-sarcoma-tailored, not plain-language
rewritten, no provenance-per-assertion layer. This is the **closest credible public-good comparator**
and the most natural *partner* rather than pure competitor.

**Leal Health (formerly TrialJectory).** AI matching that "matches patients with all available
treatments based on their medical profiles, biomarkers, preferences"; ~20k trials, 150k+ patients, 4M+
matches; now also surfaces FDA-approved treatments and sells an oncologist-facing/analytics platform
([PRNewswire](https://www.prnewswire.com/news-releases/leal-health-launches-proprietary-platform-for-oncologists-to-obtain-personalized-clinical-trial-matches-for-patients-301838315.html),
[FierceBiotech](https://www.fiercebiotech.com/cro/leal-health-launches-new-analytics-platform-enhance-patient-recruitment)).
*Strengths:* consumer-friendly, free to patients, large scale, biomarker-aware. *Weaknesses:* for-profit,
revenue from pharma/recruitment analytics (incentive misalignment), it explicitly *does* eligibility
matching and ranking — the exact things the Hee-Lee Oss plan refuses — collects patient PII, general-oncology
(not pediatric-sarcoma depth), opaque algorithm (no per-assertion provenance).

**Massive Bio.** AI matching (Synergy-AI; "neuro-symbolic multi-agent" platform) over 19,000+ active
trials, 200k+ patients, concierge navigation, 11 languages/18 countries, with a 2026 prospective study
claiming 4x faster matching ([massivebio.com](https://massivebio.com/),
[BusinessWire study](https://www.businesswire.com/news/home/20260409537626/en/)). *Strengths:* large
scale, multilingual, concierge support, published evidence, biomarker/EHR-aware. *Weaknesses:* for-profit
and pharma-funded, does eligibility matching + concierge "best options" (ranking-adjacent), PII-heavy,
not pediatric-sarcoma-specific, proprietary/closed.

**Antidote (formerly TrialReach).** B2B precision-recruitment engine: "Antidote Match" uses structured
eligibility criteria + algorithms to match patients, powering search for 250+ patient communities/health
portals, ~15M patients/month ([antidote.me](https://www.antidote.me/),
[CB Insights](https://www.cbinsights.com/company/trialreach)). *Strengths:* structured-eligibility tech,
embedded across advocacy/health portals, scale. *Weaknesses:* fundamentally a *recruitment* business
(sponsor-funded — the patient is the product), eligibility-matching by design, not open, not
pediatric-sarcoma-specific.

**ASCO / CancerLinQ.** ASCO's real-world-data/quality platform; *note CancerLinQ wound down in 2024*,
relevant as a cautionary tale that even well-resourced oncology-data initiatives are hard to sustain.
ASCO maintains patient-facing education (Cancer.Net). *Strengths:* clinician-trusted brand, education
assets. *Weaknesses:* not a consumer trial finder; sustainability lesson for any data project.

**Patient-advocacy / pediatric-oncology finders.** COG (Children's Oncology Group) — world's largest
childhood-cancer research network, 200+ institutions, runs the trials but is **not** a family-facing
plain-language finder ([childrensoncologygroup.org](https://childrensoncologygroup.org/)). NCI-COG
Pediatric MATCH (precision-medicine trial). Sarcoma/childhood-cancer foundations (e.g., Little Warrior
Foundation/SPADA focused on Ewing's; Paula Takacs Foundation; Sarcoma Coalition members), NCI's MyPART
rare-tumor network ([NCI MyPART](https://www.cancer.gov/pediatric-adult-rare-tumor/participate/partners)),
and hospital programs ([cure4thekids parent guide](https://cure4thekids.org/pediatric-cancer-clinical-trials-what-parents-need-to-know/)).
*Strengths:* trusted, mission-aligned, community reach — **ideal partners/reviewers.** *Weaknesses:* most
point families *back* to ClinicalTrials.gov or a phone line; few offer a curated, plain-language,
provenance-backed trial explainer. **This is the open gap.**

**EU CTIS (clinicaltrials.eu) & WHO ICTRP.** CTIS is the EU trials portal (public, no registration),
designated a WHO ICTRP **primary registry in April 2025**; ICTRP aggregates registries worldwide
([EMA designation](https://www.ema.europa.eu/en/news/clinical-trials-information-system-designated-who-primary-registry),
[CTIS portal](https://euclinicaltrials.eu/)). *Strengths:* authoritative non-US coverage, open, fills
ClinicalTrials.gov's geographic gap. *Weaknesses:* even more clinician-grade and harder to use than
ClinicalTrials.gov, different/younger data model, no plain-language layer — a future cross-source
opportunity, not a competitor.

**Net:** the comprehensive tools are unreadable; the readable tools are commercial matchers that do
exactly what Hee-Lee Oss refuses (and monetize patient data / recruitment). Nobody combines
**Ewing/pediatric-sarcoma curation + plain language + open/non-commercial + provenance + an engineered
no-advice/no-eligibility boundary.**

---

## 3. Gaps we can fill

1. **A plain-language *explainer*, not a matcher.** Every readable competitor matches/ranks; the unmet
   need is "what *is* this trial, in words I can read at 2 a.m., with a source for every sentence" —
   without the tool deciding anything for the family.
2. **Pediatric/AYA-sarcoma depth.** All major matchers are general-oncology; none curate the Ewing/
   pediatric-sarcoma set with clinician-reviewed scoping and a precision/recall gold set.
3. **Open, non-commercial, no-PII, no-account.** Removes the structural incentive conflict of
   recruitment-funded platforms and the privacy cost of profile-based matching.
4. **Provenance on every assertion + honest freshness.** No competitor exposes per-field provenance or a
   runtime staleness fail-safe; given documented registry-status unreliability (§1.2) this is a
   genuine trust differentiator.
5. **An engineered care-team redirect for the questions families actually ask.** "Does my child
   qualify / which is best / will it work" handled with kind, fail-closed refusal — a safety feature no
   matcher provides (they answer those questions, which is the risk).
6. **A predatory-trial safety layer** (§1.4) — actively flagging pay-to-participate / unproven-cell
   listings — that registries and matchers do not provide.
7. **Bridging the trial record to vetted education** (NCI/PDQ etc.) and to *questions to ask your
   oncologist* — the "here's a trial → here's what to ask" bridge nobody safely builds.
8. **Geographic honesty** — disclosing US/registry coverage limits rather than implying "no trials
   exist," with a path to EU CTIS/ICTRP cross-coverage.

---

## 4. Differentiators to win

- **Safety-first by construction, not by disclaimer.** The single strongest, most defensible position:
  an *informational explainer that provably refuses* eligibility/ranking/prognosis/advice — the
  opposite of the matcher category — verified by an adversarial red-team gate in CI.
- **Provenance + honest freshness as trust currency.** Every sentence sourced; stale "recruiting"
  records flagged, not silently served — directly answering the registry's documented weakness.
- **Dual clinician + patient-advocate veto gate.** Lived-experience review (tone, dignity, no false
  hope) co-equal with clinical accuracy — a governance posture commercial tools structurally lack.
- **Open + non-commercial + PII-free.** CC-BY data, MIT code, no account, no patient data sold or
  stored — trustworthy precisely because there is no recruitment or data incentive.
- **Depth in a neglected, high-need niche.** Ewing/pediatric-AYA-sarcoma curation, where rarity makes
  trials central and existing tools thinnest.
- **Mission alignment makes the strongest competitors into partners.** NCI search, COG, sarcoma
  foundations, and ICTRP/CTIS are collaborators, not rivals — the open, non-commercial stance is what
  lets them adopt it.

---

## 5. Claude API leverage

**Where Claude genuinely improves the product (all behind the provider-neutral LLM client; all
clinician+advocate-gated before shipping; all retrieval-grounded to the source record only):**

1. **Plain-language summarization of trial entries.** Turn dense `briefSummary` / `detailedDescription`
   into the fixed, safe sections (what it explores, who it generally studies, what's involved, where/
   status, what to ask your care team) at ≤ grade 8 — the core value. Grounded to the record;
   no-source-no-claim.
2. **Restructuring free-text eligibility criteria into readable, neutral form.** ClinicalTrials.gov
   eligibility is manually-curated free text; Claude can parse inclusion/exclusion into a clean,
   *facts-about-the-trial* list (never second-personed, never a verdict) — high-value because the raw
   text is the least readable field.
3. **Translation + reading-level adaptation.** Multilingual rendering and grade-level tuning of vetted
   content — each language/level then re-gated by clinician + advocate (translated content is HIGH-tier).
4. **Question-prompt generation** ("questions to bring to your oncologist about NCT…") — framed as
   prompts, never advice.
5. **Faithfulness / safety eval assistance** — Claude as an *adversarial red-teamer and distortion
   detector* in the eval harness (independent of the generation path), and to draft the intent
   classifier's hard cases.
6. **Fixed-definition explainers** (what "Phase 2" / "recruiting" / age bands mean) generated *once*
   from NCI/PDQ sources, reviewed, then frozen — so the model never improvises clinical meaning at
   runtime.

**Where Claude must NOT decide (hard boundaries — these are product requirements, not preferences):**

- **NEVER determine or imply eligibility** ("you/your child qualifies/doesn't"). Only a clinician can.
  Criteria are presented as trial facts; the fail-closed classifier refuses-and-redirects eligibility
  intents.
- **NEVER rank, recommend, or call a trial "best/most promising,"** and never imply efficacy or
  outcomes.
- **NEVER state prognosis, survival odds, or treatment advice.**
- **NEVER fabricate or extrapolate trial facts** — outputs are grounded strictly to the source record;
  an unsourced sentence is a build-failing defect; the independent output screen blocks advice-like
  language defense-in-depth.
- **NEVER be the source of currency** — freshness comes from the ClinicalTrials.gov re-fetch +
  staleness fail-safe, not the model; "recruiting" is always paired with "verify with the site."
- **NEVER ship un-reviewed** — every patient-facing model output passes the dual oncologist + advocate
  gate (and per-language review for translations) before publication. The model drafts; humans clear.

---

## 6. Ten concrete optimizations

1. **Add a predatory/unproven-trial exclusion filter** (§1.4): clinician-reviewed heuristics to flag/
   exclude pay-to-participate, non-IRB, or known-bad-actor listings, plus a "you should never pay to
   join a legitimate trial" plain-language safety note. Make it a first-class M0/M1 requirement.
2. **Harden the freshness model against recently-updated-but-wrong records** (§1.2): cross-check
   overall-status vs. completion dates, auto-flag internal inconsistencies, and *always* pair
   "recruiting" with "confirm with the site" regardless of staleness window. Add the corresponding
   metric.
3. **Define a tiered re-review SLA** (§1.5): full dual sign-off for new trials and meaning-changing
   edits; lightweight reviewer-confirmation for status-only changes — with a per-trial review-time
   estimate feeding the partner ask, so the gate doesn't become a freshness bottleneck.
4. **Add an "implicit eligibility inference" failure category** to the faithfulness/safety eval (§1.1),
   and enforce that criteria are never second-personed.
5. **Design the NCT-ID lookup path explicitly** (§1.10c): "my doctor mentioned NCT0…" is a top use
   case; make single-trial deep-linking a first-class, fast, offline-cacheable flow.
6. **Ship monolingual first; treat each language as a gated expansion** (§1.6) with budgeted per-language
   clinician+advocate review — never auto-publish machine translation of HIGH-tier content.
7. **Add a legal/liability gate** (§1.8): Terms of Use, explicit "not a medical device / not clinical
   decision support" stance, jurisdictional (FTC/EU-MDR) review, and an incident-response runbook.
8. **Trauma-informed, low-bandwidth, offline-capable UX** (§1.7): static export + service-worker cache,
   grade-6 core safety/redirect copy, caregiver usability testing (not just automated readability),
   and screen-reader testing of the citation affordance.
9. **Pursue NCI / COG / a sarcoma foundation as partner-reviewers, and frame NCI's live
   information-specialist line as the human escalation path** the tool routes to (turn the closest
   comparator into the safety net).
10. **Plan ICTRP/CTIS cross-coverage as a roadmap item with geographic-honesty UX now**: disclose
    US/registry coverage limits in v1 so a non-US family is never told "no trials exist."

---

## 7. Parallel & perpendicular spin-offs

- **`ewing-eligibility-structuring`** — an open, reviewed library/dataset that parses ClinicalTrials.gov
  free-text eligibility into structured, neutral, *facts-about-the-trial* fields (no matching). Reusable
  by researchers and other open finders; directly feeds §5.2.
- **`ewing-family-guide`** — a plain-language, vetted-source "newly diagnosed / relapsed: what a trial
  is, what phases mean, what questions to ask, how to spot a predatory clinic" guide (education layer,
  shippable independently and lower-risk than per-trial summaries).
- **`ewing-info-translations`** — per-language, clinician+advocate-reviewed translations of the guide
  and fixed explainers (the plan already references this sibling); generalizes to other rare cancers.
- **Generalized `rare-disease-trial-finder`** — the same safety-first, no-match, provenance-backed
  pattern abstracted to any rare disease (the finder is mostly disease-agnostic below the scope filter);
  breadth only behind per-disease dual review.
- **`question-prompt-lists`** — an open, reviewed corpus of "questions to ask your care team about a
  trial / about Phase N / about relapse options," consumable by any advocacy site.
- **MCP server (`clinicaltrials-mcp` / `ewing-trials-mcp`)** — expose the *reviewed, provenance-tagged,
  staleness-flagged* dataset (not raw registry) as an MCP tool so any Claude-based agent can answer
  family questions *with the same no-advice/no-eligibility guardrails baked in* — a high-leverage way to
  distribute the safety layer, not just the data.
- **`registry-freshness-monitor`** — a small open service that audits ClinicalTrials.gov status
  discrepancies (the §1.2 problem) for the sarcoma set; useful to researchers and a credibility asset.
- **Predatory-trial watch list** — an open, clinician-curated flagging dataset of pay-to-participate /
  unproven-cell listings, reusable across the patient-advocacy ecosystem.

---

## 8. Open questions for the maintainer

1. **Browse-only vs. free-text query?** The plan flags this; given the desperate-parent threat model,
   does v1 ship *browse/filter-only* (removing the riskiest advice-elicitation surface) and add a
   gated query layer later?
2. **Is the predatory/unproven-trial filter in scope for v1?** (Recommended yes — it's a HIGH-tier
   safety gap, §1.4.) Who defines the heuristics, and does excluding a listed "trial" carry its own
   liability/justification burden?
3. **What is the realistic per-trial reviewer time, and how many trials are in the Ewing/AYA-sarcoma
   scope?** This sizes the dual-gate and the partner ask (§1.5).
4. **How will "recruiting" be presented given documented ~47% unreliability** (§1.2)? Always
   verify-with-site? Withhold recruiting claims past a stricter window?
5. **NCI as partner vs. competitor.** Should the project formally route to / co-develop with NCI's
   search + information-specialist line rather than duplicate it?
6. **Geography at launch** — US/ClinicalTrials.gov-only with honest disclosure, or include EU CTIS/ICTRP
   from v1 (more coverage, more provenance/data-model complexity)?
7. **Legal posture** — who provides the legal review confirming "not a medical device / not clinical
   decision support," and in which jurisdictions (US FTC, EU MDR)?
8. **Languages at launch** — monolingual-first (recommended) or which prioritized languages, each with
   its own reviewer capacity?
9. **Sustainability** — given CancerLinQ's 2024 shutdown, what is the funding/maintenance model for the
   re-fetch + dual-re-review cadence beyond the pilot?
10. **Outcome harm-metrics** — beyond "zero advice incidents," how are near-misses (family nearly
    directed to a closed/predatory trial) captured without collecting PII?
