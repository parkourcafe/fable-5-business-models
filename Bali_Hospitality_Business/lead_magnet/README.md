# Lead Magnet — F&B Leakage Self-Check (funnel playbook)

TrueCount Bali · Concept C-03 · Added 2026-07-13

## Why this exists

The red-team's sharpest hit on the winner was the **cold-outreach problem**: the
base case (decision_log D-001) assumes no existing relationships, which lengthens
the sales cycle and raises CAC. A free, high-value lead magnet fixes exactly that —
it is the top of the funnel that precedes the paid audit:

> **Lead magnet (free, quantifies the pain) → warm contact → 30-day Leakage Audit
> (Rp 7.5M paid) → monthly retainer → cross-venue data → AI module.**

Giving a venue owner a concrete number about *their own* leakage does three things
at once: (1) it delivers real value before we ask for anything, so the next contact
is a follow-up, not a cold pitch; (2) it demonstrates competence and the method;
(3) it starts a relationship and a contact record we can nurture. This is the
cheapest possible first touch, and it de-risks the CAC assumption directly.

## What it is

`index.html` — a self-contained, offline interactive calculator. A Bali venue
owner enters monthly F&B revenue, an estimated food-cost %, and ticks which of five
core controls they run consistently. It instantly returns:

- an **estimated recoverable monthly leakage in rupiah** (and annualized);
- a **0–100 leakage risk score** with a color meter;
- **equivalences** ("= X× a controller's annual salary lost per year");
- their **top missing controls ranked by rupiah impact**, each with a one-line fix;
- a **free 8-point receiving-audit checklist** (the "gift" they keep);
- a clear CTA to the paid 30-day audit.

Nothing is stored; the math runs in the browser. No email is required to see the
number (email capture would be added only at deployment, gated *after* the result
so the value is delivered first).

## The methodology (honest, sourced — this matters)

The estimate is deliberately conservative and fully disclosed on the page:

- **Anchor:** the only published Bali quantification — a Seminyak property measured
  with actual food cost **15.77% over standard** when purchasing/receiving/storage
  controls were not executed (evidence ledger **E-008**; PIB academic study; single
  property; MEDIUM confidence). The excess works out to ~**13.6% of food COGS**.
- **Control weighting:** that 13.6% "ceiling" is split across five controls
  (independent counts 4.0% · receiving audit 3.5% · recipe costing 2.5% · bar
  weighing 2.0% · dedicated controller 1.6%). The estimated *recoverable* gap =
  the sum of the weights for the controls the owner is **missing**. A venue with
  all five in place shows ~0% recoverable, with a stated irreducible ~2% floor
  ("even best-run venues lose this").
- **Leakage estimate** = food COGS × recoverable-gap %. A ±(50%…130%) range is
  shown so no single figure is presented as precise.

**Honest simplifications flagged on the page:** food COGS is approximated from total
F&B revenue × food-cost % (bar revenue isn't separated — bar leakage is described
qualitatively and kept *out* of the headline number to stay conservative); the
anchor is one property; controls overlap in reality. The page repeatedly states
this is an **estimate for orientation, not a measurement and not a savings
promise** — consistent with the project's "promise the process, not the outcome"
discipline. A lead magnet that over-claims would poison the exact trust the whole
business is built on.

## How it's used in the field

1. **Distribution (warm-first):** share the link where the ICP already is — via the
   founder's/ecosystem's existing venue relationships, BRCA / expat-owner
   communities, and 1:1 WhatsApp. It is not a mass-marketing gimmick; it's a
   conversation opener. (Ties into the wedge/ecosystem thesis: warm distribution
   through channels like the user's own hospitality network sharply lowers CAC.)
2. **The opener** (pair with `../outreach_scripts.md` §1): "Before I pitch you
   anything — here's a 30-second self-check that estimates what your kitchen is
   likely leaking. See your number first, then decide if the conversation's worth
   having."
3. **The follow-up is now warm:** "You scored 72 — that's ~Rp 11M/month estimated.
   Want the real figure? The 30-day audit measures it in your kitchen." The
   transition to the paid audit is a continuation, not a cold ask.
4. **Data seed:** every completed self-check (at deployment, with consent) becomes
   a lead record and the first data point of the cross-venue benchmark that
   underpins the later AI/platform phase.

## Guardrails

- **No deployment / no capture yet.** This is a local draft. Email capture, any
  storage, and any analytics would require a UU PDP notice and consent and are
  deliberately absent. Marked DRAFT on the page.
- **Neutrality preserved.** If distributed through an ecosystem partner (Other
  Bali / KORA), it must still present TrueCount as the independent party — the
  product's value is having no relationships on the client's kitchen to protect.
- **Bahasa Indonesia version** should be produced with a native speaker before use
  (the ICP skews expat-owned, so English-first is defensible, but a bilingual
  version widens reach).

## Reverse lead magnet (stronger variant): Menu Margin X-Ray

`menu_margin_xray.html` applies the "reverse lead magnet" pattern more fully than
the Self-Check: instead of asking the owner to input numbers, it works from the
**venue's own menu** (in the live version, auto-loaded from a GoFood / website
link; in this demo, a sample beach-club menu is pre-filled and editable). It
estimates per-dish food cost and gross margin from Bali category benchmarks,
flags the **margin-killers** (food cost ≥35%) and the **hidden heroes** to push,
and shows a blended menu food-cost %. Then it routes to the audit with an honest
handoff: *"menu margin is only the theoretical picture — the real leak (portioning,
receiving, waste, bar shrink) is what the audit measures."*

Why this is the strongest opener for cold outreach: input is essentially zero
(their menu link), the output is unmistakably *theirs* (their real dishes), and it
sits exactly on the pain TrueCount sells against. Cold-email sequence:

1. *"Noticed your menu on GoFood. I ran a quick margin x-ray over it — 5 dishes
   look like they're pulling your profit down. OK if I send the breakdown for your
   menu?"* → reply.
2. *"Here's the x-ray on your menu — top-5 margin-killers and 5 under-pushed heroes.
   The real per-dish cost we measure in the 30-day audit. 15-min call?"*

**Honesty guardrail (same discipline):** the x-ray uses category benchmarks, NOT
the venue's real recipes/portions/suppliers — the page says so plainly and frames
the number as orientation, not measurement. A fake-custom "analysis" is the exact
thing the cold-email market already learned to detect; the value has to be real
(their actual menu, honest benchmarks) or the technique backfires.

## Files

- `index.html` — Leakage Self-Check lead magnet (open in any browser; offline).
- `menu_margin_xray.html` — Menu Margin X-Ray reverse lead magnet (offline).
- `README.md` — this playbook.
