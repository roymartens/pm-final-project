# Experimentation Plan

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md` — part of your submission.
> It becomes the **Experimentation Plan** slide of your Module 6 final deck.

## Overview

Before building more, we test one question in a 4-week pilot with 3 accounts, including the largest enterprise account: does a one-tap "Delivered" bring stop completion back into RouteLogic and give dispatchers a live board? Drivers in each account are split into two groups. One group uses One-Tap Delivered, the other keeps the current three-screen flow. A baseline week comes first, because no baselines for time to mark delivered or in-app completion exist yet. All thresholds are proposals, as in the hypothesis.

## What you're testing

| Element | Detail |
|---|---|
| Hypothesis under test | Because drivers like Diego tap through three screens at the doorstep and text their dispatcher instead, a one-tap "Delivered" flow will bring stop completion back into RouteLogic and give dispatchers a live board. |
| Experiment design (A/B, etc.) | A/B test by driver within each of 3 accounts, 4 weeks, after 1 baseline week. Control: current flow. Variant: One-Tap Delivered with undo, offline queue and a "Can't deliver" path. Stops that require proof are analysed separately from stops that don't. |
| Primary metric | Median taps and time to mark a stop delivered: 3 screens to 1 tap, and median time down 50%. Second primary signal: share of stops marked delivered in-app. |
| Dispatcher metric | Time from the driver's tap to the board showing Delivered (target within 5 s of sync), and confirmation texts, calls or WhatsApp messages per route. |
| Guardrail metric | Core Dispatch CSAT stays at 4.0 or above. Delivery record accuracy does not drop (no wrong or missing "delivered" statuses). More than 10% of proof records pending after 24 hours counts as a breach. |
| Decision rule (ship / kill / pivot) | Ship (scale) if the primary metric improves by 30% or more with guardrails intact. Pivot at 10 to 30%. Kill below 10%. Any guardrail breach pauses the test whatever the primary metric shows. |

**Pilot gate (must pass before the test starts):** the stop list loads offline (BUG-2050), the dispatcher board updates within the target (BUG-2072), taps survive an app crash (BUG-2031), and the CS lead confirms which stops require proof. The audit of the three old screens must show that none is a mandatory step.

**Risks:** small sample of drivers per account, dispatchers who see both groups on one board, and illustrative current-flow steps until the real screens are audited.

## Findings & decision _(after running it)_

Not run yet. To be completed after the 4-week pilot.
