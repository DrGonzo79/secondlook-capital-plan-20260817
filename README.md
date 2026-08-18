# SecondLook: Loan-rejection recovery for healthy small businesses

> Turn “declined” into a lender-ready next move.

[Live build-plan companion](./index.html) · [Product diagnostic](./docs/OFFICE_HOURS.md) · [CEO review](./docs/CEO_REVIEW.md)

## The bet

SecondLook serves U.S. owner-operated businesses with $250K–$2M revenue, 2+ years operating history, and a recent bank decline. Today, owners do not know whether the problem is documentation, cash-flow presentation, lender fit, or a true credit weakness. The paid wedge is simple: **A paid, non-broker readiness audit of the rejection letter and three months of statements**.

## Why now

Newsletter cites 60% of small businesses seeking financing, 22% receiving none, and 60% of online-lender users paying more than expected, referencing Federal Reserve survey data. These are source claims to validate, not guaranteed market facts. Rejection creates an urgent, high-intent moment; the first 25 files can be analyzed manually to learn lender-fit patterns.

## Product

**Workflow:** Upload docs → redact and extract → cash-flow checks → explain decline hypotheses → human review → lender-fit shortlist and action plan.

**Example:** Atlas HVAC · $612K TTM revenue · Decline: “cash-flow coverage” · 3 fixable gaps · Reapply readiness 68/100.

**MVP:** secure onboarding, source capture, deterministic core calculation/checklist, human review, version history, delivery, billing, and failure telemetry.

## Business model

Free decline decoder → $499 audit → $1,500 application rebuild → $199/mo readiness monitoring → disclosed referral revenue where lawful. Illustrative: 100 audits/month at $499 = ~$599K annual audit revenue before rebuild services; compliance costs are material. Difficulty: High: financial regulation, sensitive data, explainability, and lender neutrality.

## Technical plan

Start with TypeScript, Next.js, Postgres, object storage, a durable job queue, and one notification provider. OCR/extraction can use document AI; calculations are deterministic; narrative explanations are grounded in cited fields and reviewed by a qualified human. See [architecture](./docs/ARCHITECTURE.md).

## Moat, validation, and risks

**Moat thesis:** Outcome-linked lender-fit dataset, trusted explanations, and compliance-grade handling—not a generic chatbot.

**Validation:** sell three concierge pilots, shadow five real workflows, and require renewal before adding integrations. **Primary risk:** Could be treated as brokering, credit advice, or deceptive lead generation; counsel must define state-by-state boundaries before referrals.

## 30/60/90

30 days: observe and pre-sell. 60 days: productize the repeated workflow. 90 days: prove retention, gross margin, and one repeatable channel. [Detailed roadmap](./docs/ROADMAP.md).

## Source

Summarized from Ideabrowser’s public idea page: [Loan-rejection recovery for healthy small businesses](https://www.ideabrowser.com/hub/ideas/a-lender-matchmaker-for-profitable-businesses-that-banks-reject-986dae31). No private newsletter text, tracking URLs, or subscriber metadata is included.
