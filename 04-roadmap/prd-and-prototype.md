# PRD & Prototype Sprint

> **Module 4 · Lab 2.** Repo file `04-roadmap/prd-and-prototype.md` — part of your submission.

## Responses

- **The "Now" feature I'm scoping (name + one-line core description):**  
  One-Tap Delivered. A single "Delivered" tap on the stop screen replaces the three-screen flow, so a driver with one hand free can complete a stop and move straight to the next one.
- **My finalized Must-Haves (after overriding the AI):**  
  (1) One Delivered action on the stop screen. (2) Large one-handed tap target (at least 72 pt). (3) Instant on-screen confirmation, with status sent to the dispatcher. (4) Works offline: saved on the device and synced in order. (5) 5-second undo. (6) Event tracking of taps and time to mark delivered.
- **What I demoted from Must → Should/Won't, and why:**  
  Auto-advance to the next stop, retry state, optional proof and dispatcher timestamp moved to Should: they help, but a driver can complete a stop without them. Audit of the three old screens moved to Could (V2): it is a risk, so I will ask the CS lead whether anything on them is mandatory. Voice, compliance redesign (B1), Start Route (P2), AI ETAs, analytics, alerts and customer notifications are Won't (NOW), to protect the scope.
- **One thing my PRD makes explicit that a vague brief would have missed:**  
  What happens offline and on a double tap. A tap without signal is saved on the device and never shown as "Sent", and a second tap within 1 second is ignored, so the dispatcher never sees a wrong or duplicate "delivered" status (guardrail: delivery record accuracy).
- **Where the prototype revealed a gap in my PRD logic (what I updated):**  
  "Can't deliver" was a dead button, because the PRD only described the happy path. I added a reason sheet (No answer, Wrong address, Access blocked), a "Not delivered" confirmation with undo, and the same offline queue. Failed attempts are excluded from the time-on-task average. The reasons are placeholders until dispatchers' real codes are known.
- **My shareable prototype URL:**  
  https://roymartens.github.io/pm-final-project/04-roadmap/one-tap-delivered-prototype.html

## Stress test: pain-point coverage and dependencies

Checked against the 12 research notes and 10 bug reports. Added after the first PRD draft.

**Covered:** BUG-2055 / UXR-01 (three-screen flow), UXR-08 / UXR-04 (failed delivery hard to find, via Can't deliver).

**Added as dependencies and edge cases (the prototype has a control for each):**
- **BUG-2050, offline doesn't cache the stop list.** One-tap offline only works if the stop list is on the device. Pilot gate: the route loads in airplane mode before go-live.
- **BUG-2072, dispatcher status lags 20-60 min.** Our 5 s sync target depends on the dispatcher board updating. If it lags, dispatchers still won't see the benefit and may keep texting. Pilot gate: board shows Delivered within the target.
- **BUG-2031, crash loses the route.** Saved-on-device taps must survive an app crash and restart, and sync afterwards.

**Not covered, by decision:** BUG-2079 Start Route (P2), BUG-2044 reassignment delay (a stop reassigned after delivery needs an edge case in V2), BUG-2061 proof upload (optional proof is Should), BUG-2068 routing quality and BUG-2085 GPS drift (not relevant).

**Compliance:** not covered. The evidence is coordinator-side only (14.6 min step) and not in Diego's flow. The audit of the three old screens (Could) must confirm that none is a mandatory step.

## Proof of delivery (added after a second stress test)

We first treated proof as optional. Nothing in the data says so (BUG-2061, UXR-07: drivers retake photos repeatedly), so both flows now model it. In the prototype, stops 2 and 4 require proof.

- **Current flow:**  
  3 steps for stops without proof, 4 steps with proof (the photo is an extra step before confirming).
- **One-tap flow:**  
  1 tap without proof. With proof, "Delivered" opens one capture screen: 2 taps.
- **Proof status is separate from delivery status:**  
  "Delivered · proof pending upload" retries in the background and never blocks the next stop. The dispatcher board shows "Delivered (proof pending)". A control simulates upload failure (BUG-2061).
- **Time on task is measured separately** for stops with and without proof, so the 50% target is not distorted.
- **Still unknown:**  
  which accounts and parcel types require proof, and whether the real three screens include it. The CS lead must confirm before the pilot, and the audit of the three screens is now a pilot prerequisite, not a "Could".

## Caveats

- Thresholds (72 pt, 200 ms, 5 s, 1 s) are my proposals, not validated values.
- There is no baseline yet for time to mark delivered; it needs instrumenting in the pilot.
- The "current flow" in the prototype is illustrative: the real three screens are unknown.

## Dispatcher side (added after the story review)

The problem starts with the dispatcher's blind spot (Module 1), and One-Tap Delivered is how it gets fixed at the source. The prototype's "Dispatcher sees" panel shows the effect: a delivered stop appears on the board once synced, "Delivered (proof pending)" while the photo uploads, and stays "In progress" for 20 s when the lag toggle (BUG-2072) is on.

- **Success for the dispatcher:**  
  the board shows Delivered within 5 s of sync, and confirmation texts, calls or WhatsApp messages per route fall. Both baselines must be instrumented in the pilot.
- **Dependency:**  
  if the board lags 20 to 60 min (BUG-2072), dispatchers won't see the benefit and may keep texting, so the pilot gate includes board freshness.
- **Not in this scope:**  
  reassignment delay (BUG-2044) and other dispatcher actions. The one-tap feature gives the dispatcher live status, not new dispatch tools.
