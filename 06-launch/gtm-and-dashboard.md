# GTM Launch Plan, RouteLogic (B2B)

| Field | Value |
|---|---|
| Feature | One-Tap Delivered: a single "Delivered" tap replaces the three-screen flow |
| Goal | Awareness |
| Launch tier | L, Multi-channel |

## Goal & Audience
- **Goal:**  
  Awareness leading to trial. Existing drivers and dispatchers know that marking a stop delivered is now one tap, and try it. By day 14 after GA, at least 60% of active drivers in the target accounts have seen the change and at least 40% have used it. These targets are proposals, to be set from pilot baselines.
- **Target audience:**  
  Three groups, each with a different message.
  - **Drivers** use the feature: "one tap instead of three screens".
  - **Dispatchers** benefit from faster status: "you see delivered stops sooner", but only once the board lag is fixed.
  - **Ops managers and CS leads** control the message and the renewal. They are reached first.
  - The largest account, which is trialling the competitor, comes first and must be one of the 3 pilot accounts.

## Launch Tier
- **L, Multi-channel.** The size is justified by the risk to the largest account and by the feature sitting at the core of the product, not by the size of the change. The commercial value of that account is not yet quantified and must be added before sign-off. Reaching the whole base needs several channels. Paid media is not part of the tier, because it mostly reaches non-customers.

## Channels
1. **Owned:**
   - CS-led account briefings for ops managers. They pass the message on.
   - An in-app card with a 15-second demo, shown at route or shift start, never on the stop screen, where it would distract a driver at the doorstep.
   - A WhatsApp-ready GIF and a short message that dispatchers and depot leads can forward to drivers, plus a depot huddle or toolbox talk. Drivers and dispatchers already coordinate through WhatsApp and texts (UXR-02), so a corporate release email is not a driver channel. Keep the email for ops managers only.
2. **Earned:** A short customer story from a pilot account, published only if the pilot results are good and the customer approves. A LinkedIn post by the PM supports it, but it reaches the market, not drivers or dispatchers, so it is secondary.
3. **Paid:** None for this goal. The sponsored newsletter is cut: its readers are mostly non-customers. Revisit it for a later new-customer goal.

## Enablement & Assets
- A 15-second demo video and a WhatsApp-sized GIF.
- A one-page CS talk track: the problem (three screens in the rain), the change (one tap), and what to say about proof photos.
- A short FAQ covering the "Can't deliver" flow, proof-required stops, and offline behaviour.
- A driver quick-start card, in the app.
- A release email template for ops managers.
- **Launch gate (must be true before the awareness push):**  
  the pilot confirms that the stop list loads offline (BUG-2050), that the dispatcher board updates within the target (BUG-2072), that taps survive an app crash (BUG-2031), which stops require proof, and that Core Dispatch CSAT stays at or above 4.0. If the gate fails, we delay the announcement, not the pilot.
- **Gaps to close before launch:**
  - Name an owner and a date for each item.
  - Confirm the budget figure, which does not exist yet.
  - Check designer capacity, since one designer covers the video, GIF, card and email.
  - Check engineering capacity for the in-app card and the instrumentation.
  - Get the CS lead's answer on proof rules.

## Ownership, Budget & Timeline
- **Ownership & budget:**  
  *Roles are placeholders until names and dates are confirmed.*

| Activity | Owner (role) |
|---|---|
| GTM plan and metrics | PM |
| Account briefings, talk track, FAQ, depot huddles | CS lead |
| Demo video, GIF, quick-start card, email design | Designer |
| In-app card and event instrumentation | Engineering (owner to be named) |
| Customer story approval | CS lead |
| LinkedIn post | PM |
| Metrics dashboard | PM (owner to be named) |

  Budget is small: no paid media, only modest in-product and email costs. The figure is not yet confirmed.
- **Timeline:**
  - **Weeks 1-5:** pilot with 3 accounts, including the largest: 1 baseline week plus the 4-week test (see the experimentation plan). No public announcement. Collect baselines and check the launch gate.
  - **Week 5:** go/no-go on the launch gate.
  - **Weeks 6-9:** GA release.
  - **Weeks 6-7:** awareness push (briefings, in-app card, GIF and huddles, email to ops managers).
  - **Day 7 and day 14 after GA:** metric checks.

## Success Metrics
- **Metrics:**
  - **Reach:** share of active drivers in the target accounts who saw the in-app card or demo. Target 60% by day 14.
  - **Trial:** share of active drivers who used One-Tap Delivered at least once. Target 40% by day 14.
  - **Dispatcher trust:** share of delivered stops that show on the dispatcher's board within 5 s of sync, and confirmation messages (text, call, WhatsApp) per route. Dispatchers are told "you see delivered stops sooner" only after the board-lag gate passes.
  - **Outcome (lagging):** share of stops marked delivered in-app, against the pilot baseline.
  - All targets are proposals. Baselines come from the pilot, because none exist yet.
- **Bad signal to watch for:**  
  Checked at day 7 and day 14.
  - Reach above 60% but trial below 25%.
  - The in-app share of delivered stops is below the pilot baseline.
  - Dispatcher texts and WhatsApp volume are unchanged (CS lead samples accounts).
  - Core Dispatch CSAT drops below 4.0.
  - More than 10% of proof records are still pending after 24 hours.
- **Likely post-launch decision:**
  - Trial below 25%: fix the in-app entry point and the message before spending more on announcements.
  - Reach and trial both on target: move on to the next roadmap item (Start Route as primary action).
  - Any guardrail break (CSAT, delivery record accuracy, proof pending): pause the rollout.
