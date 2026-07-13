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

## D-006 — Two execution incidents during Phases 2–3 (recovered, no data loss)

**Date:** 2026-07-13
1. Tournament run 1 lost 3 agents (investor judge, 2 skeptics) to a session usage
   limit; resumed from workflow cache after the 05:00 UTC reset — all 12 agents
   completed, every concept scored by all three judges.
2. Validation run 1: all three dossier agents were blocked by a safety classifier
   ("output schema too large to classify safely"). Fixed by flattening the dossier
   schema into markdown-string fields (same 20 items); resumed from cache (legal
   agent replayed free). No content was lost; the incident cost one retry cycle.

---

## D-007 — Phase 3 validation results and WINNER SELECTION: C-03

**Date:** 2026-07-13
**Inputs:** three 20-item validation dossiers with live re-verification of all
skeptic open items (`top_three_analysis.md`), three independent red-team audits
(`red_team_report.md`), legal deep dive (`legal_and_regulatory_review.md`).

**Red-team verdicts:** all three GO_WITH_CONDITIONS, none with an unresolved
fatal flaw. Corrected 24-month founder-cash pictures:
- C-03: base ≈ $41k, upside ≈ $75k, honest downside ≈ −$4k (red team corrected
  the dossier's −$800); durable, non-event-driven demand; arithmetic reproduces.
- C-10: dossier base $47.9k, but red team found the pre-Aug-1 panic already
  harvested, 52% of revenue in an unevidenced monitoring retainer (already
  automated by VillaTax software at $29/mo), zero-churn assumption invalid —
  realistic base $25–35k with event-decay risk.
- C-16: dossier base $21.8k invalidated by red team (contradicts its own
  kill-switch; 12x expected-loss arithmetic error in the ROI pillar; zero
  observed willingness-to-pay for waste paperwork; trains its own replacement).

**Winner-selection gate applied to C-03 (spec WINNER SELECTION):**
| Criterion | Result |
|---|---|
| Score ≥ 75/100 | PASS — 77.0 (highest in field) |
| Evidence from ≥ 3 source categories | PASS — job ads, academic study (E-008), operator forum (E-016), vendor pricing pages, salary guides, news |
| Recurring and expensive problem | PASS — weekly COGS variance; venues continuously fund cost-control headcount |
| Clearly identifiable paying buyer | PASS — venue owner (often expat) / GM; owner-only reporting protocol |
| Measurable financial value | PASS — IDR-quantified variance vs venue's own baseline; corrected food-only ROI stated honestly (1.05–1.6x, pilot must prove per-venue) |
| Credible 30-day pilot | PASS — prepaid Rp7.5M fixed-fee leakage audit, process-promise only |
| No unresolved fatal legal/operational risk | PASS with GATE 0 — red team: unresolved_fatal = FALSE. The founder-status flaw is CONDITIONAL and resolvable: proceed only as Indonesian citizen (PT Perorangan, KBLI 70209) or with a genuine Indonesian operating co-founder; foreign-solo path is explicitly NOT viable within budget |

**DECISION: C-03 — fractional F&B cost-control bureau — is the winner.**
Rationale vs runners-up: highest score; the only finalist whose demand is durable
rather than enforcement-event-driven; cleanest legal profile per the legal agent;
best risk-adjusted 24-month founder cash after red-team corrections; downside
bounded at roughly −$4k against a $10k budget; the paid pilot itself is the
demand test (analogy-based willingness-to-pay is the key residual risk, and it
is resolved for ~$300 of outreach cost within 4 weeks by the kill threshold).

**Red-team conditions ADOPTED into the plan (binding):**
1. GATE 0: resolve founder legal structure before any spend beyond ~$500.
2. Kill threshold enforced verbatim: <3 prepaid audits from 30 documented
   pitches in weeks 1–4 → stop.
3. Customer-ROI math re-based on FOOD-ONLY COGS (no food+bev conflation);
   beverage module sold as differentiator, never the ROI headline.
4. Plan capped at 8–10 clients / 3-person team; 12-client case is upside only.
5. Controllers paid above freelance-equivalent (≥ Rp8M/mo loaded), staggered
   client assignments, owner-only reporting.
6. Downside case restated at −$4,000 (honest floor incl. wind-down).
7. Rolling pitch-list maintained from month 1 (treadmill management).

---

## D-008 — Company name and brand budget

**Date:** 2026-07-13
Name: **TrueCount Bali** (descriptor: "Independent F&B Cost Control"). Practical,
bilingual-friendly, communicates the core mechanism (independent physical
counts). Brand work is capped per spec at ~10% effort: one name, one simple
CSS-level identity (palette + wordmark), landing page copy, no logo iterations.

---

## D-009 — Financial model built; upside reconciled downward

**Date:** 2026-07-13
`financial_model.xlsx` implements the C-03 dossier cases with all red-team
corrections (controller pay Rp9.6M loaded; converting clients pay the audit fee
once with setup credited — no double-counted one-time revenue; downside honors
the kill-switch with a pilot refund and month-12 wind-down). Computed outputs
(Python-verified, since spreadsheet formulas aren't evaluated at build time):
Base **$39,174** / Upside **$64,569** / Downside **−$3,968** founder cash over
24 months; cumulative breakeven month 5 (base) / 4 (upside). The dossier's
$74.7k upside was reduced ~$10k by the corrections; all project documents now
cite the model figures. The winner still clears every gate with wide margin
(base ≈ 4x the $10k budget in 24-month founder cash; floor ≈ −$4k).

---

## D-010 — Definition-of-Done audit passed; project complete

**Date:** 2026-07-13
An independent auditor agent verified the finished project against the actual
files on disk (not claims): all 18 spec deliverables present and non-empty;
evidence quotas re-counted from the CSVs (156 signals / 109 operator-side /
10 source categories / 39 locations — all quotas exceeded); all 5 CSVs parse
cleanly (prospect list exactly 50 rows, tournament 20 concepts with three
numeric judge totals each); all 12 Definition-of-Done items verifiable from
index.html; all 21 unique local links resolve; all 5 HTML files fully
self-contained (inline JS passes node --check); financial model sheets and
formulas verified, and an independent recompute reproduced $39,174 / $64,569 /
−$3,968 to the dollar; winner identity consistent across index.html, decision
log, and business plan; guardrails held (no personal contact data collected;
all outward-facing drafts marked not-deployed/not-distributed).

**Verdict: PASS, zero blockers.** Two minor cosmetic notes; the missing DRAFT
marker on one_page_pilot_offer.md was fixed in this commit. Per the spec's
AUTONOMY RULE, completion is reported only now that the Definition of Done is
satisfied and independently verified. Guardrail summary for the whole run:
nothing published or deployed, no one contacted, no money spent, no paid APIs
used; work committed to branch `claude/bali-hospitality-b2b-iyg5m3`.

---

## D-011 — Lead magnet added (top-of-funnel, reverse-magnet style)

**Date:** 2026-07-13
Added at the user's direction: a free interactive "F&B Leakage Self-Check"
(`lead_magnet/index.html`, self-contained, offline) plus a funnel playbook
(`lead_magnet/README.md`). Purpose: a warm top-of-funnel step BEFORE the paid
30-day audit — it quantifies a venue's likely leakage in its own rupiah from a
few inputs, then routes to the audit ("estimate → measured number"). Directly
attacks the red team's cold-outreach / CAC concern (D-001 assumption) by
delivering value before any ask. Methodology is anchored to E-008 (the 15.77%
published benchmark) with control-weighted mitigation, a ±(50–130%) range, and
explicit "estimate not measurement, not a savings promise" framing consistent
with the project's honesty discipline. No deployment, no data capture, no
tracking; marked DRAFT. Linked from index.html (Sales materials section).

This is a strategic-overlay deliverable, not a change to the validated base
recommendation; the winner and all base-case numbers stand.

---

## D-011 — Post-delivery strategic layer: reverse lead magnets + wedge addendum

**Date:** 2026-07-13 (follow-on work after the base project passed DoD)
At the user's direction, two strategic layers were added on top of the validated
base case (which remains authoritative and unchanged):

1. **Reverse lead magnets** (`lead_magnet/`): a free funnel that precedes the paid
   audit, directly relaxing the cold-outreach weakness (D-001). Two self-contained,
   offline artifacts: `index.html` (Leakage Self-Check — quantifies estimated
   leakage in the owner's own rupiah) and `menu_margin_xray.html` (Menu Margin
   X-Ray — works from the venue's own menu, the stronger "you built this for me"
   reverse magnet). Both are labeled ESTIMATES (category benchmarks, not the
   venue's real recipes) to preserve the project's honesty discipline; the paid
   audit remains what turns estimates into measured numbers. Playbook + cold-email
   sequence in `lead_magnet/README.md`.

2. **Wedge → data → AI-platform addendum** (`strategy_addendum_wedge_to_platform.md`
   + `financial_model_wedge.xlsx`): reframes the service as Phase 1 of a larger
   play — earn trust, accumulate a cross-venue cost dataset, then (gated on demand)
   build a benchmarking layer and AI modules. Explicitly does NOT project platform
   revenue (that would be the "platform before demand" anti-pattern); phases 2–3 are
   governed optionality with go/no-go signals. The one honestly quantifiable change
   — warm distribution via an existing ecosystem + the lead-magnet funnel — is
   modeled: **ColdBase $39,174 → WarmDist $64,515 founder cash over 24 months
   (+$25,341 / ≈65%), after a modeled 10% channel rev-share**, breakeven month 4 vs
   5, 16 vs 8 clients by m24. Python-verified; the base workbook is left untouched
   for comparison. The addendum also flags the independence tension (bundling into a
   venue-facing parent erodes the neutrality that IS the product) with mitigations.

These are strategic overlays; the base recommendation and all base-case numbers
stand exactly as validated. Guardrails unchanged: nothing published/deployed/
contacted, no spend, no paid APIs.

---

(End of log.)
