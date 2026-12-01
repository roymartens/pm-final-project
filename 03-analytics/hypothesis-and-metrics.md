# Hypothesis & Success Metrics

> **Module 3 · ★ Deliverable 3.** Repo file `03-analytics/hypothesis-and-metrics.md` — part of your submission.
> It feeds the **Problem, Value & Hypothesis** slide of your Module 6 final deck.

## Finalized product hypothesis

> Based on [qual + quant evidence], I believe that [solving X] for [persona] will result in [outcome], as measured by a [X%] change in [success metric]. I will protect [guardrail metric] and make a go/no-go decision after [decision window].

**Short version**

Because drivers like Diego tap through three screens at the doorstep and compliance takes 14.6 min vs. a 3 min benchmark, I believe a one-tap stop-completion and compliance flow will bring frontline work back into RouteLogic, as measured by a 50% cut in compliance check time. I will protect Core Dispatch CSAT (4.0 or above) and decide after a 4-week pilot.

**Full version**

Based on **Diego's quote that completing a delivery takes three screens in the rain, so he texts his dispatcher instead (UXR-01, BUG-2055), and on the snapshot data (drivers' Compliance CSAT of 2.8, a 14.6-minute compliance task vs. a 3-minute benchmark, and daily time lost up from 9 to 31 minutes)**, I believe that **making stop completion and compliance proof a one-tap flow** for **delivery drivers like Diego** will result in **drivers completing stops in-app instead of by text, which cuts daily time lost and reduces complexity-driven churn**, as measured by a **50% reduction** in **median time to complete a compliance check (14.6 → about 7 min)**. I will protect **Core Dispatch CSAT (at or above 4.0) and compliance record completeness**, and will make a go/no-go decision after **a 4-week pilot with at least 2 accounts and 5,000 completed stops**.

## Hypothesis inputs

| Field | Answer |
|---|---|
| **Qualitative evidence (M2)** | UXR-01, Diego: "To mark a stop delivered I tap through three screens. In the rain, at a doorstep, with a package in one hand. I've started just texting my dispatcher instead." (BUG-2055). His "Start Route" button, used about 30 times a day, is buried (BUG-2079). |
| **Quantitative evidence (M3)** | Drivers rate Compliance 2.8/5 (Weak), while 64% of drivers use it daily. Coordinators take 14.6 min on Compliance Checks vs. a 3 min benchmark (nearly 5×). Daily time lost to workarounds went from ~9 to 31 min (3.4×). Coordinator NPS fell from +18 to −12. |
| **Persona** | Diego, a three-year delivery driver who completes dozens of stops a day, often outdoors with his hands full. Goal: mark each stop delivered and start the next one quickly, without breaking his flow. Confirmed friction: the stop-completion flow, which includes compliance proof, takes three screens, so he texts his dispatcher instead. |
| **Problem you are solving** | Completing a delivery, including its compliance proof, takes too many steps, so frontline users leave the tool for texts and WhatsApp. |
| **Strategic outcome** | Drivers complete stops in-app instead of by text, so dispatchers get live data and no longer rely on workarounds. That cuts the daily time lost (31 min) and complexity-driven churn (4 of 5 accounts), which supports the largest account's renewal and NPS recovery from −12. |
| **Primary success metric** | Median time to complete a compliance check falls 50%, from 14.6 min to about 7 min. Secondary: drivers' Compliance CSAT rises from 2.8 to 3.5 or more. |
| **Guardrail metric** | Core Dispatch CSAT stays at 4.0 or above (drivers 4.3, coordinators 4.1). Compliance record completeness and audit pass rate must not drop. |
| **Decision window** | A 4-week pilot with at least 2 accounts, including the largest enterprise account, and at least 5,000 completed stops. Scale if the primary metric improves by 30% or more with guardrails intact. Pivot at 10–30%, and kill below 10%. |

## Success metrics

| Metric | Type | Target | Why it matters |
|---|---|---|---|
| _North-star:_ Weekly frontline users who complete their daily dispatch workflow in-app (Assign → Compliance → Handoff) | Outcome (lagging) | Workflow completion up from 31% to 55% or more at Shift Handoff, within 2 quarters | It shows frontline teams run live operations in RouteLogic again instead of working around it. It ties to the NPS decline (+18 → −12) and complexity-driven churn (4 of 5 accounts). |
| _Leading indicator:_ Median time to complete a compliance check | Behavioural (leading) | −50%, from 14.6 min to about 7 min in the 4-week pilot. Secondary: drivers' Compliance CSAT from 2.8 to 3.5 or more | Compliance is the slowest step (+11.6 min vs. benchmark) and has the weakest frontline CSAT among the core features. A change here shows within weeks, well before NPS or churn move. |
| _Guardrail:_ Core Dispatch CSAT, plus compliance record completeness and audit pass rate | Product health (protective) | Core Dispatch CSAT stays at 4.0 or above (drivers 4.3, coordinators 4.1). Compliance completeness and audit pass rate do not drop | Speeding up compliance must not break the features frontline users already rate highly, or weaken the compliance coverage managers rate at 3.9. |

> Note: Targets beyond the snapshot baselines (55%, 2 quarters, 30%/10% thresholds, 5,000 stops, 4 weeks) are proposals. Compliance time and workflow completion are coordinator data, while the persona is a driver.
