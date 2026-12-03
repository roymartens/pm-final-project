# Diego's Future-State Journey: RouteLogic Velocity

![Diego, delivery driver](diego-journey-img/diego.jpg)

**Persona:** Diego, a three-year delivery driver who completes dozens of stops a day, often outdoors with his hands full.
**Goal:** Mark each stop delivered and start the next one quickly, without breaking his flow.
**Today's misery:** Three taps across three screens at a rainy doorstep, so he texts his dispatcher instead (UXR-01, BUG-2055).
**Strategy:** Reclaim operational simplicity by stripping away legacy noise and making the tool the fastest for everyday work.

The visual service blueprint is in [diego-future-state-journey.html](diego-future-state-journey.html) (download it with the `diego-journey-img/` folder and open it in a browser). *Photos are AI-generated for illustration only.*

| 1. Start the Route | 2. Stay in Sync En Route | 3. Deliver at the Doorstep | 4. Recover and Move On |
|---|---|---|---|
| ![Stage 1](diego-journey-img/stage1.jpg) | ![Stage 2](diego-journey-img/stage2.jpg) | ![Stage 3](diego-journey-img/stage3.jpg) | ![Stage 4](diego-journey-img/stage4.jpg) |

## Emotion curve

Illustrative, based on the research quotes (UXR-01, 02, 03, 07, 11) and the target design. Not measured data.

| Stage | Today (inferred from research) | With Velocity (target) | Pain point addressed |
|---|---|---|---|
| 1. Start the Route | 😕 Hunting for the button | 🙂 Calm | BUG-2079 fixed |
| 2. Stay in Sync En Route | 😠 Driving the wrong way | 😌 In control | BUG-2044 fixed |
| 3. Deliver at the Doorstep | 😫 Soaked, 3 taps, texting | 😅 Relieved | BUG-2055 fixed |
| 4. Recover and Move On | 😤 Retaking photos | 😎 Confident | BUG-2061 / 2050 / 2031 fixed |

## Service blueprint

### 1. Start the Route
- **User action:** Opens app, taps pinned Start Route → route begins in one tap.
- **Internal state:** Feels calm and ready → attention stays on the road, not menus.
- **Touchpoints:** Pinned Start Route, role-based home.
- **Backstage (dispatcher and ops):** Board shows route "Started" instantly. Dispatcher stops asking by text.
- **Support systems:** Role-based Velocity mode; enterprise modules hidden, not deleted.
- **Pain point addressed:** Start Route buried 2–3 levels deep (BUG-2079) → now pinned on home screen.

### 2. Stay in Sync En Route
- **User action:** Gets push on reassignment, taps Acknowledge → never follows a stale route.
- **Internal state:** Feels informed and in control → trusts the app over WhatsApp.
- **Touchpoints:** Push notification, Acknowledge button, updated route.
- **Backstage (dispatcher and ops):** Dispatcher reassigns and sees an "Acknowledged" receipt. No WhatsApp check.
- **Support systems:** Event-driven sync, under 5s, with delivery receipts.
- **Pain point addressed:** 8–15 min reassignment lag (BUG-2044) → delivered in under five seconds.

### 3. Deliver at the Doorstep
- **User action:** Hands over package, taps once → stop closes, photo and time attached.
- **Internal state:** Hands full and rushed → one thumb, one tap, with undo if wrong.
- **Touchpoints:** One-tap Delivered, camera, undo toast.
- **Backstage (dispatcher and ops):** Stop flips to Delivered with photo and timestamp. Board stays trustworthy.
- **Support systems:** Single-tap completion; proof auto-attached to the stop record.
- **Pain point addressed:** Three taps across three screens (BUG-2055) → single-tap completion.

### 4. Recover and Move On
- **User action:** Enters dead zone, photo queues and retries → proof uploads without retakes.
- **Internal state:** Sees "saved, syncing" → moves on, confident nothing is lost.
- **Touchpoints:** "Saved, syncing" status, report failed delivery.
- **Backstage (dispatcher and ops):** Dispatcher sees "pending upload", then proof arrives. Nothing to chase.
- **Support systems:** Offline-first cache, photo retry queue, crash-safe route persistence.
- **Pain point addressed:** Silent upload failures, blank offline route, crashes (BUG-2061/2050/2031) → nothing lost.

## 3 Competitive Advantages over the Manual Workaround (texting, paper)
1. One tap updates driver, board and record → no double entry.
2. Photo and timestamp attach automatically → audit-ready proof a text can't give.
3. Dispatcher sees completion in seconds → no human relay, no stale board.

## The dispatcher's mirror journey

Diego is the source of the data, and the dispatcher is who suffers when it is missing. The "Backstage" lines above show the dispatcher's side. In short:

| Stage | Dispatcher today (inferred from research) | With Velocity (target) | Evidence |
|---|---|---|---|
| 1. Start the Route | Asks drivers by text whether they have started | Board shows "Started" | BUG-2079 (P2, not in the first release) |
| 2. Stay in Sync En Route | Reassigns, then checks by WhatsApp that the driver saw it | Acknowledged receipt, no check needed | UXR-02, BUG-2044 (not in the first release) |
| 3. Deliver at the Doorstep | Reads "delivered" texts and updates the board by hand, or doesn't | Stop flips to Delivered with photo and time | UXR-01, UXR-09, BUG-2072 (first release) |
| 4. Recover and Move On | Calls the driver to chase a missing photo or stop list | Sees "pending upload", then the proof arrives | UXR-03, UXR-07, BUG-2061 |

**Scope note:** the first release (One-Tap Delivered, P1) covers stage 3 and its dispatcher side. Stages 1, 2 and 4 are the wider Velocity vision, tied to P2 and later items (BUG-2079, BUG-2044, BUG-2061/2050/2031), and are not promised by the pilot. The prototype's "Dispatcher sees" panel demonstrates stage 3 from the dispatcher's view.
