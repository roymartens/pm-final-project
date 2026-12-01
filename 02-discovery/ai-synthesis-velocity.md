# Product Health & Insights Summary

## Executive Summary
RouteLogic's back-end capabilities, especially admin reporting, remain strong, but the frontline experience is failing at the moments that matter most: reassigning routes, completing stops and recovering from failures. Crashes, sync delays and offline gaps have eroded driver and dispatcher trust, pushing both onto WhatsApp, texts, screenshots and paper manifests. Feature accumulation has buried core actions, so the technical depth that won enterprise deals is now a driver of adoption decline, a competitor trial and renewal risk.

## Thematic Synthesis

### 1. Technical Stability & Resilience
Frontline users cannot rely on the app when conditions are imperfect: long routes, weak signal and no connectivity. Failures cause lost work and fallback behaviours (paper manifests held by 5 of 7 drivers, daily route screenshots, phone calls to the office). Photo upload failure compounds this through silent errors.

- **Critical:** Crash mid-route on Android 12/13 with ~40+ stops; the remaining route is lost (BUG-2031; UXR-03, ~20 minutes lost).
- **High:** Offline mode does not cache the stop list; the route is blank without signal, blocking rural routes (BUG-2050; UXR-06).
- **High:** Proof-of-delivery upload fails silently (~35% failure on weak signal), with no retry queue or confirmation, so drivers retake photos repeatedly (BUG-2061; UXR-07).

### 2. Real-Time Sync & Operational Trust
Dispatch is only as good as the data in transit. Delays in both directions mean dispatchers cannot trust the board and drivers act on outdated instructions, so parallel systems (WhatsApp) have become the de facto source of truth.

- **Critical:** Reassignments take 8–15 minutes to reach drivers, with no push notification; drivers follow stale routes (BUG-2044; UXR-02).
- **Medium:** Driver status lags 20–60 minutes on the dispatcher dashboard; completed stops show "in progress" (BUG-2072; UXR-09). Severity is arguably understated given the trust impact, which matches the pattern above.

### 3. Core Workflow Efficiency & Discovery/UX
Feature growth without removal has made the product's most frequent actions slow and hard to find. Frontline users report using a small fraction of the product while struggling to locate it. This is the strongest link to the enterprise competitive threat and is reinforced by the focus group, where all seven drivers rated core-action speed above new features.

- **High:** "Mark delivered" takes 3 taps across 3 screens with no single-tap option; it is the top frontline complaint and drives off-platform workarounds (BUG-2055; UXR-01).
- **Medium:** Start Route and Mark Delivered sit 2–3 levels deep, with no configurable home screen (BUG-2079; UXR-11).
- **High (research-derived):** Navigational complexity prevents one-day onboarding; users cannot find "report a failed delivery" (UXR-08, UXR-04).
- **Low:** The onboarding tutorial cannot be reopened and there is no in-app help for failed deliveries (BUG-2090).

### 4. Algorithmic Routing Quality
Route optimisation lacks local knowledge. Drivers routinely override it, which undermines the value of the feature and the product's claim to be the fastest tool for live operations.

- **Medium:** Optimisation ignores road closures, traffic and access constraints (docks, one-way streets), and local overrides cannot be saved (BUG-2068; UXR-05).

### 5. Enterprise Value vs. Frontline Fit (Strategic Context)
Buyers value the admin and reporting depth, but the daily experience is dragging down adoption. A leaner competitor positioned on routing is under evaluation by the largest account, and renewal is cited as at risk (UXR-04, UXR-10). The commercial scale of this risk is not yet quantified in the data.

### Minor Technical Debt
GPS pin drift of up to 200m in dense urban areas causes incorrect "arrived" auto-detection (BUG-2085); onboarding tutorial and help gaps (BUG-2090).

## Data Caveats
Evidence is 12 qualitative notes and 10 bug reports, with a small driver sample. Several severities (such as sync lag) may be understated relative to user impact. Usage analytics are needed to confirm the "5% of features" claim.
