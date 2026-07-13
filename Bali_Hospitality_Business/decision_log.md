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

(Entries continue as the project progresses.)
