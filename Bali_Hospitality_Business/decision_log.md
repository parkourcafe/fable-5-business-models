# Decision Log

Project: Find and Build the Highest-Potential B2B Hospitality Business for Bali
Execution date: 2026-07-13
Executor: Claude (autonomous run per master_prompt.md AUTONOMY RULE)

This log records every material assumption, decision, and deviation made during
execution. Entries are chronological. Each entry states the decision, the
rationale, and the alternative that was rejected.

---

## D-001 — Founder inputs left blank: conservative assumptions adopted

**Date:** 2026-07-13
**Status of inputs:** Budget, founder legal status, founder strengths, and local
relationships were all left as bracketed placeholders in master_prompt.md.

**Assumptions adopted (per spec instruction to assume conservatively and continue):**

1. **Startup budget: USD 10,000 maximum** (the spec's stated default when blank).
2. **Founder legal status: UNKNOWN → dual-track analysis.** The legal review
   analyzes both (a) an Indonesian citizen / existing local PT and (b) a foreign
   founder. Because a compliant PT PMA requires a minimum investment plan of
   IDR 10 billion (far above USD 10,000), the *recommended structures* are
   evaluated primarily for the case that the founder either is an Indonesian
   citizen, has an Indonesian co-founder holding majority equity legitimately,
   or operates through an existing Indonesian company. Nominee arrangements are
   excluded per spec. Foreign-founder constraints are documented explicitly in
   legal_and_regulatory_review.md rather than assumed away.
3. **Founder strengths: generalist with functional sales and operations
   competence; no in-house software engineering team.** Consequence: business
   models requiring custom software before first revenue are penalized in
   scoring; managed-service-first models are preferred (consistent with spec).
4. **Existing local relationships: none.** Consequence: sales-cycle estimates
   assume cold outreach; no warm-intro advantage is credited in any financial case.

**Rejected alternative:** pausing to ask the founder. Rejected because the
AUTONOMY RULE forbids blocking questions.

---

## D-002 — Deliverables location

All deliverables are saved in `Bali_Hospitality_Business/` inside the project
repository (the connected project folder). `master_prompt.md` is stored at the
repository root as the governing specification. Work is committed to branch
`claude/bali-hospitality-b2b-iyg5m3`.

---

## D-003 — Research method

Phase 1 evidence collection runs as a parallel multi-agent workflow with eight
independent research lanes (hotel ops/procurement; restaurant ops/food cost;
waste/sustainability/compliance; revenue/OTA/direct booking; staffing/training;
maintenance/utilities; Indonesian legal/licensing; competitors/substitutes),
followed by an independent completeness critic and targeted gap-fill agents.
All agents use live web search, are instructed to prefer sources from the last
24 months (2024-07 onward), to label every claim EXTRACTED vs INTERPRETED, and
to mark anything unverifiable as UNVERIFIED. No statistic, company, quote,
regulation, or price may be invented; gaps are documented instead.

**Constraint noted:** no prospects are contacted, nothing is published or
deployed, no money is spent, and no paid external APIs are used at any point
in this project.

---

---

## D-004 — Phase 1 evidence collection completed and quota-verified

**Date:** 2026-07-13
**Method:** 14 agents (9 research lanes incl. wildcard, 1 completeness critic,
4 gap-fill agents), ~620 live web searches/fetches, ~1.23M tokens.

**Results vs spec quotas:**
- 156 unique pain signals collected (quota ≥60) → `research_evidence.csv` / `pain_signals.csv`
- 109 flagged operator-side (quota ≥20)
- 10 distinct source categories (quota ≥3): job ads, industry associations,
  government/official, news media, academic, forums, supplier sites, software
  review sites, operator interviews/blogs, OTA/review platforms
- Areas covered: all six named clusters + East Bali (Amed/Candidasa), North Bali
  (Lovina/Buleleng), Nusa Penida/Lembongan (justified by evidence found there)
- Confidence mix: 61 HIGH, 87 MEDIUM, 6 LOW, 2 UNVERIFIED (labeled per spec)
- 145 competitor/substitute records → `research/competitors_phase1.csv`

**Critic verdict:** PASS_WITH_GAPS. Critic flagged ~13 semantically near-duplicate
signals (e.g. villa discount spiral recorded twice; Suwung landfill closure recorded
with conflicting dates across two lanes). Even discounting all 13, quotas hold
(143 ≥ 60). The conflicting Suwung dates are carried into Phase 3 validation as an
open verification item rather than silently reconciled. Critic's four gap requests
(willingness-to-pay pricing evidence; under-covered segments; East/North Bali;
operator payment evidence) were executed as gap-fill agents before closing the phase.

**Storage decision:** raw agent JSON archived at `research/phase1_raw.json` for
traceability; downstream agents consume `research/lane_summaries.md` (digest),
`pain_signals.csv`, and `research/competitors_phase1.csv` by reading files rather
than receiving pasted context, to keep evidence verbatim and auditable.

---

## D-005 — Idea tournament completed; top three selected

**Date:** 2026-07-13
**Method:** 3 generator agents (24 raw concepts) → tournament chair merged to a
field of 20 distinct concepts (C-01..C-20) → 3 independent judges (veteran Bali
operator, skeptical CFO, conservative investor) scored the spec's weighted
100-point rubric → 5 fresh-context skeptic agents attacked the top 5 with live
web re-verification. First run lost 3 agents to a session usage limit; resumed
from cache after reset so all 12 agents completed — every concept has all three
judge scores. Full data: `idea_tournament.csv`, raw in `research/phase2_raw.json`.

**Ranking (judge average):** C-03 CostControl Bureau 77.0 · C-10 Relist & Defend
76.0 · C-16 Waste Compliance Officer-as-a-Service 75.0 · C-08 RevDesk 73.0 ·
C-01 PurchasingDesk 70.0 · (15 others 49.7–65.0).

**Auto-reject filter:** 6 concepts tripped spec rejection criteria and were flagged
in the CSV (C-20 grey-zone unlicensed job placement; C-06/C-11 unresolved licensed-
sector risk; C-04/C-17 no credible 30-day paid pilot; C-15/C-14 unmeasurable ROI).
None of the top 5 tripped any criterion.

**Skeptic outcomes:** all five top concepts received PROCEED_WITH_CAUTION; zero
KILL verdicts. Material caveats carried into Phase 3 validation as mandatory
verification items:
- C-03: founder-status conditionality (on-site delivery requires work-authorized
  structure); "100+ vacancies" lead-count was ~10x inflated keyword counting;
  cost-controller salary anchor unverified; ESB software (Rp200-499k/outlet/mo)
  is the price-umbrella threat from below.
- C-10: enforcement trigger (Aug 1, 2026 OTA delisting of ~1,600 properties)
  CONFIRMED live, but windfall oversold — owners notified since June 1, agencies
  pitching since March; fast re-registration path only works for WNI-owned,
  correctly-zoned villas; monitoring-retainer recurring layer weak.
- C-16: pain evidence is the ledger's strongest (298 KLH sanction decrees, July 1
  sorting mandate, Suwung closure) and all CONFIRMED live, but no license freeze
  has actually been executed as of Jul 13; government pivoting toward free
  assistance; observed WTP (Rp450k/mo physical service) vs proposed Rp1.5-2.5M
  paper-layer retainer is an unresolved pricing gap.

**Decision:** advance C-03, C-10, C-16 to top-three validation (spec order: the
three highest scores; all cleared skeptic review). C-08 and C-01 are documented
alternates if a fatal flaw emerges in validation.

---

(Entries continue as the project progresses.)
