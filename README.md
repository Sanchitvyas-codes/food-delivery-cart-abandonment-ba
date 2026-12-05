# Business Analysis Case Study: Reducing Cart Abandonment on a Food Delivery App

**Role:** Business Analyst (self-initiated case study)

**Full document:** [`BA_Project_Cart_Abandonment_BRD.pdf`](BA_Project_Cart_Abandonment_BRD.pdf) (9 pages)

> **Note:** QuickBite is a **fictional** company and every figure (checkout volume, abandonment rate, order value, margin) is an **assumption** made for practice. The aim is to show the BA process and documentation, not real company results.

## The problem

QuickBite, a food delivery app, loses **30% of checkout sessions** before payment. Exit surveys and support tickets (assumed) point to three causes:

1. Fees appear only on the final screen, which causes price shock.
2. New users must create an account before they can order.
3. Card payments time out, and the error message does not help.

**Goal:** cut checkout abandonment from **30% to 22%** within two quarters, without hurting average order value.

**Business case (assumed numbers):** 500,000 checkout starts a month x 8 points recovered = 40,000 extra orders a month. At Rs 350 average order value and an 18% margin, that is about **Rs 25.2 lakh extra margin per month**.

## What is in the document

| Section | What it covers |
|---|---|
| Executive summary | Problem, solution and expected impact in a few lines |
| Business problem and case | Background, assumptions table, expected impact |
| Stakeholders | 6 groups with interest, influence and how the BA engages each |
| Scope and objectives | In scope, out of scope, 3 SMART objectives |
| As-Is process | Current checkout flow with the three exit points marked |
| To-Be process and gap analysis | New flow and a table mapping each gap to a change and user story |
| Requirements | 12 user stories with acceptance criteria, plus non-functional requirements |
| Prioritisation and rollout | MoSCoW table and a 3-phase release plan |
| SWOT and risks | SWOT plus a risk register with likelihood, impact and mitigation |
| KPIs and A/B test plan | 5 metrics (baseline, target, type) and a test plan with a guardrail metric |
| Wireframe | One-screen checkout with each element linked to a user story |

## Process flows

**As-Is:** users leave at forced sign-up, at the late fee reveal and after the generic payment error.

![As-Is checkout flow](images/as-is-checkout-flow.png)

**To-Be:** fees show in the cart, guests can use a phone OTP, UPI comes first, and a failed payment keeps the cart.

![To-Be checkout flow](images/to-be-checkout-flow.png)

## Wireframe

![Checkout wireframe](images/checkout-wireframe.png)

## BA techniques used

- Stakeholder analysis (influence and interest)
- Business case with explicit assumptions
- As-Is / To-Be process mapping and gap analysis
- User stories with acceptance criteria
- MoSCoW prioritisation and phased rollout
- SWOT and risk register
- KPI definition, guardrail metrics and A/B test design
- Low-fidelity wireframing

## Resume bullet

> Authored a BRD for a (fictional) food-delivery app checkout redesign: stakeholder analysis, As-Is/To-Be process flows, 12 user stories with acceptance criteria, MoSCoW prioritisation, risk register and KPI framework with an A/B test plan targeting a drop in cart abandonment from 30% to 22%.

## Interview talking points

- Why fees are shown in the cart (US-01) and why it is a Must-have: it removes the biggest cause of price shock.
- Why average order value is a **guardrail metric**: showing fees early could lower order value, so the A/B test must watch it.
- How the 3 phases reduce risk: Must-haves go to 10% of users first.
- What I would do with real data: replace the assumed baselines with funnel analytics and measure drop-off at each checkout step (US-12).
