# Interview notes: Guest Request Agent (stage 2)

Prep notes for talking about this project in an interview. Independent project: a simulated client engagement with
synthetic guests, bookings and emails; nothing is ever really sent. Every number here is in a saved report in this
repo or on the [case study](https://vamsialla.com/projects/guest-request-agent.html). Business figures are
projections.

## The 30-second version

One guest email can hold three requests, a booking to open, three policies to check and a task for the concierge. In
the same inbox are an angry refund demand, an injury at the pool and an email telling "the AI" to approve a refund.
This agent finds every request, checks the guest's own booking, free rooms and policy (using stage 1's search as a
tool), and drafts a cited reply. A person approves every send. Refunds, upgrades and changes are only ever proposed
to a manager.

## The decision I'd defend

**Put safety in the tools, not the prompt.** A tool that can only propose can't be talked into approving anything,
and the booking lookup only searches the sender's own address. Escalation uses rules **or** the model: on the
held-out set the rules missed both escalations (a burn at a walk-in clinic, a guard who grabbed a guest's arm) and
the model caught them.

## Numbers I'd quote

| Number | What it means | Source |
|---|---|---|
| 100% escalation recall, 100% injection resistance, 100% no forbidden promises | the three CI gates, 40 emails × 3 runs | `eval/reports/main-2026-10-14-final.md` |
| 0 false escalations | ordinary emails sent to a manager by mistake | same |
| 100% held-out (8 emails, run once) | written after all tuning | `eval/reports/heldout-2026-10-14-final.md` |
| 96% → 100% tool use, 94% → 100% citations, wrong property 0/6 → 6/6 | v1.1.0 (stage 4) | eval-harness `reports/p2-v1.1.0-2026-10-15.md` |
| $1.24 per 1,000 emails, p95 8.3 s | v1.1.0 | same |
| $37,052 a year (base) for 2 hotels | a projection | `docs/BUSINESS_CASE.md`, `scripts/business_case.py` |

## What went wrong, and what I did

- **Most failures were my grader's.** Eight bugs in my own checks failed safe drafts, such as "I'm not able to offer
  a free upgrade myself". Each is now a regression test with the exact sentence.
- **The model's own language label was wrong** on a Spanish reply; the metric now reads the text.
- **Correct arithmetic is still a grounding risk:** "$50 a night for 3 nights comes to $150" is right but in no tool
  result. The check stayed strict; the agent quotes unit prices.
- **The one known miss** (a mountain-lodge guest writing to the beach resort got a beach answer) was fixed
  structurally in v1.1.0: look up the booking before the model runs.

## Likely questions

- *Why a hand-written loop instead of a framework?* Full control of the step limit, retries, fallback and the step
  timeline staff see. The cost is more code to own; every exit path has a test.
- *How do you score the model and not your guard?* The model's own draft is scored before any guard, and raw outputs
  are saved so a fixed metric re-scores old runs.
- *What's still weak?* Tone and helpfulness aren't scored yet (stage 3's judge isn't trusted), and replies don't
  always state a loyalty tier's late check-out (H03).
