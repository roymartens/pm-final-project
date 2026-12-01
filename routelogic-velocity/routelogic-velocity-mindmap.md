# RouteLogic Velocity: Brainstorm Mindmap

Audiences: **D** = Drivers, **X** = Dispatchers/coordinators, **M** = Ops/regional managers (buyers)

```
                          ROUTELOGIC VELOCITY
                 "Fastest way to spot & resolve live delivery issues"
```

## 1. Core jobs-to-be-done
- **D:** Start route in one action. Complete a stop with proof, hands-full and in the rain. Know the current route and stops. Report a failure (damaged, no access, absent) fast.
- **X:** See true fleet state at a glance. Reassign and be sure the driver got it. Spot a late or at-risk stop before the customer calls. Contact the right driver with context.
- **M:** Prove SLA and cost performance. Keep frontline adoption high. Justify renewal and the contract.
- **Compliance/Finance (the 5%):** Audit trail, global shipping rules, executive reporting.

## 2. Friction points
- **Too many taps:** 3 taps across 3 screens to mark delivered. Core actions buried 2–3 levels deep.
- **Latency:** Reassignment takes 8–15 min to reach drivers. Status lags 20–60 min on the board.
- **Fragility:** Crashes lose the route. Offline is blank. 35% of photo uploads fail silently.
- **Routing without local knowledge:** Closures and docks are ignored, and overrides can't be saved.
- **Complexity:** No onboarding in a day, and no in-app help for failed delivery.
- **Result:** Shadow systems (WhatsApp, texts, screenshots, paper manifests, spreadsheets).

## 3. Feature ideas, effort vs. impact

| | **Low effort** | **High effort** |
|---|---|---|
| **High impact** | **Quick wins:** one-tap Mark Delivered with undo. Pinned Start Route and Mark Delivered home. Photo retry queue with confirmation. Push on route change with an "acknowledged" receipt. Crash-safe local route persistence. | **Big bets:** true offline-first stop list and sync. Real-time event pipeline (<5s) for dispatcher board and driver app. Role-based "Velocity mode" UI (driver, dispatcher, admin). Exception inbox for dispatchers. |
| **Lower impact** | **Fill-ins:** re-openable tutorial. Contextual "report failed delivery" shortcut. Help hints. | **Defer or question:** GPS drift correction. Full traffic-aware re-optimisation. Fully customisable home screens. |

- **Mid-effort, high-value:** saved local overrides (docks, closures, one-ways) shared across the fleet. A "stale data" indicator on the board. Feature-usage telemetry to drive pruning.
- **Strategic:** the **"Hide, don't delete"** model. Move the ~95% of rarely-used features behind admin-enabled modules, so the frontline sees the lean view and enterprises keep everything.

## 4. Monetization paths and tradeoffs

| Path | Upside | Tradeoff |
|---|---|---|
| **Tiered editions** (Velocity core / Enterprise suite) | Clear packaging, plus an upgrade path | Risk of nickel-and-diming the large account that already pays for everything |
| **Velocity as a free retention play** | Protects renewal, cheapest defence | Direct revenue is zero, and the value is hard to prove |
| **Per-seat frontline pricing** (cheap driver seats) | Competes with the lean rival, grows seats | Cannibalises revenue if the full-price seats were driver seats |
| **Paid add-ons** (offline pack, analytics, integrations) | Monetises power features | Perceived as paywalling basic reliability, which would be a trust risk |
| **Outcome-based/SLA pricing** | Aligns with the value of speed | Hard to measure and attribute |

- **Principle:** don't charge for fixing reliability. Charge for scale, governance and analytics.

## 5. Retention risks and mitigations
- **Largest account defects to the competitor.** Mitigate with a joint pilot of Velocity mode, an exec sponsor, and a measured proof (time-to-complete-stop).
- **Shadow IT hardens.** WhatsApp and paper become permanent. Mitigate by fixing sync and offline first, then measuring workaround reduction.
- **Trust, once lost, is slow to regain.** Ship visible reliability fixes early and communicate them.
- **Pruning angers admins and power users.** Mitigate with opt-in modules, a changelog, and a rollback.
- **Driver churn and onboarding cost.** Mitigate with a one-day onboarding target.

## 6. Success metrics and instrumentation
- **Taps and seconds** for Start Route and Mark Delivered. Daily active frontline users. Reassignment propagation time (p95). Photo upload success rate. Crash-free routes. Workaround proxies (paper-manifest self-reports, WhatsApp mentions).
- **Gap:** no usage analytics exist yet. The "5%" claim is unverified, so instrumenting this is step zero.

## 7. Stakeholder and segment map
- **Buyer ≠ user.** M buys the reporting and D/X use the daily tool, so incentives diverge.
- **Segments differ:** rural (offline critical), urban (GPS, density), night-shift dispatch (trust in the board), enterprise vs. mid-size 3PL.

## 8. Technical and platform enablers
- Offline-first data layer. Event-driven sync with acknowledgements. Android 12/13 stability and stop-list pagination. A feature-flag and role-config framework (the foundation for "hide, don't delete"). Observability on sync latency.

## 9. Competitive and positioning
- The rival is "just routing, done well." RouteLogic's position: **the fastest tool for live ops, with enterprise depth when needed.**
- Don't match the competitor feature for feature. Win on speed-to-action and trust, while keeping compliance as a moat.

## 10. Research gaps and validation
- **Which task sends users out of the app?** Test on ride-alongs.
- Quantify the commercial exposure (ARR at risk, renewal dates).
- Sample is small (7 drivers). Validate by Android version, region and fleet size.
- Check whether severity ratings understate the sync issues.

---

## ⚡ Strategic tensions to debate

1. **Simplify vs. enterprise depth.** "Hide, don't delete" sounds free, but role-based UIs add permanent config and maintenance cost. Who owns the default?
2. **Buyer vs. user.** The people who sign the contract love the admin power, and the people who use it daily don't. Whose roadmap wins when they conflict?
3. **Reliability vs. visible features.** Offline and sync work is invisible and expensive, but a "one-tap" redesign is visible and cheap. Do we ship the demo or fix the foundation first?
4. **Pruning vs. revenue.** Removing or hiding features may break contracts or upsell paths. Does the 5% of features serve 5% of customers or 40% of ARR?
5. **Free retention fix vs. monetising Velocity.** Charging for it risks the renewal, and giving it away undercuts our margin story.
6. **Speed claims vs. proof.** The "fastest tool on the market" claim needs a benchmark we can defend, and we currently have none.
7. **Automation vs. driver control.** Smarter routing versus the drivers' own overrides. Do we trust the algorithm, or build for human judgment?
