# Hypothesis & Success Metrics

> **Module 3 · ★ Deliverable 3.** Repo file `03-analytics/hypothesis-and-metrics.md` — part of your submission.
> It feeds the **Problem, Value & Hypothesis** slide of your Module 6 final deck.

## Finalized product hypothesis

> Based on [qual + quant evidence], I believe that [solving X] for [persona] will result in [outcome], as measured by a [X%] change in [success metric]. I will protect [guardrail metric] and make a go/no-go decision after [decision window].

**Short version**

Because drivers like Diego tap through three screens at the doorstep and text their dispatcher instead, and frontline daily time lost has risen from ~9 to 31 min, I believe a one-tap "Delivered" flow will bring stop completion back into RouteLogic, as measured by a 50% cut in taps and time to mark a stop delivered and a rise in stops completed in-app. I will protect Core Dispatch CSAT (4.0 or above) and decide after a 4-week pilot.

**Full version**

Based on **Diego's quote that marking a stop delivered takes three screens in the rain, so he texts his dispatcher instead (UXR-01, BUG-2055), and on the snapshot data (daily time lost to manual workarounds up from ~9 to 31 min, coordinator NPS down from +18 to −12, and 4 of 5 accounts citing complexity as a churn reason)**, I believe that **reducing "mark stop delivered" from three screens to one tap, and surfacing "Start Route" as the primary action** for **delivery drivers like Diego** will result in **drivers completing stops in-app instead of by text, giving dispatchers live status and cutting time lost to workarounds**, as measured by a **50% reduction** in **median time to mark a stop delivered, and a rise in the share of stops marked delivered in-app (baseline to be instrumented)**. I will protect **Core Dispatch CSAT (at or above 4.0) and delivery record accuracy**, and will make a go/no-go decision after **a 4-week pilot with at least 2 accounts, including the largest enterprise account**.

## Hypothesis inputs

| Field | Answer |
|---|---|
| **Qualitative evidence (M2)** | UXR-01, Diego: "To mark a stop delivered I tap through three screens. In the rain, at a doorstep, with a package in one hand. I've started just texting my dispatcher instead." (BUG-2055). His "Start Route" button, used about 30 times a day, is buried (BUG-2079). |
| **Quantitative evidence (M3)** | Drivers rate Core Dispatch 4.3/5 (Strong), so the core is valued but hard to reach. Daily time lost to workarounds went from ~9 to 31 min (3.4×). Coordinator NPS fell from +18 to −12. 4 of 5 accounts cite complexity as a churn reason (1 of 8 two years ago). The Velocity pilot improved route-assign speed by 34%. |
| **Persona** | Diego, a three-year delivery driver who completes dozens of stops a day, often outdoors with his hands full. Goal: mark each stop delivered and start the next one quickly, without breaking his flow. Confirmed friction: three screens to mark a stop delivered, so he texts his dispatcher instead. |
| **Problem you are solving** | Marking a stop delivered takes three screens, and the core action is buried, so drivers leave the tool for texts and WhatsApp. |
| **Strategic outcome** | Drivers complete stops in-app, so dispatchers get live data and no longer rely on workarounds. That cuts daily time lost and complexity-driven churn, which supports the largest account's renewal and NPS recovery. |
| **Primary success metric** | Median time to mark a stop delivered falls 50%, and the share of stops marked delivered in-app rises. Baselines are not in the snapshots and must be instrumented before the pilot. Known baseline: 3 screens, target 1 tap. |
| **Guardrail metric** | Core Dispatch CSAT stays at 4.0 or above (drivers 4.3, coordinators 4.1). Delivery record accuracy (no wrong or missing "delivered" statuses) must not drop. |
| **Decision window** | A 4-week pilot with at least 2 accounts, including the largest enterprise account. Scale if the primary metric improves by 30% or more with guardrails intact. Pivot at 10–30%, and kill below 10%. |

## Success metrics

| Metric | Type | Target | Why it matters |
|---|---|---|---|
| _North-star:_ Share of stops marked delivered in-app (instead of by text, call or paper) | Outcome (lagging) | Up from a baseline still to be measured. Proposed: 80% or more within 2 quarters | It shows frontline teams run live operations in RouteLogic again instead of working around it. It ties to time lost (31 min), the NPS decline (+18 → −12) and complexity-driven churn (4 of 5 accounts). |
| _Leading indicator:_ Taps and median time to mark a stop delivered | Behavioural (leading) | 3 screens → 1 tap. Median time −50% in the 4-week pilot | This is Diego's moment of misery (BUG-2055). It moves within days of release, well before NPS or churn move. |
| _Guardrail:_ Core Dispatch CSAT, plus delivery record accuracy | Product health (protective) | Core Dispatch CSAT stays at 4.0 or above (drivers 4.3, coordinators 4.1). Delivery record accuracy does not drop | A faster flow must not break what frontline users already rate highly, or cause wrong "delivered" statuses. |

## Open question: compliance

Compliance is a daily frontline feature (64% of drivers, 77% of coordinators) and is rated low (drivers 2.8, coordinators 2.2). Coordinators take 14.6 min on Compliance Checks vs. a 3 min benchmark. The research does not show how compliance relates to Diego's delivery flow, so this hypothesis does not depend on it. To validate: ask drivers what the Compliance Checklist involves and where it sits in a delivery. If it is part of the three screens, add compliance time and Compliance CSAT as metrics.

> Note: Targets beyond the snapshot baselines (80%, 2 quarters, 30%/10% thresholds, 4 weeks) are proposals. In-app completion and time-to-deliver baselines are unknown and need instrumenting.
