# PRD & Prototype Sprint

> **Module 4 · Lab 2.** Repo file `04-roadmap/prd-and-prototype.md` — part of your submission.

## Responses

- **The "Now" feature I'm scoping (name + one-line core description):** One-Tap Delivered. A single "Delivered" tap on the stop screen replaces the three-screen flow, so a driver with one hand free can complete a stop and move straight to the next one.
- **My finalized Must-Haves (after overriding the AI):** (1) One Delivered action on the stop screen. (2) Large one-handed tap target (at least 72 pt). (3) Instant on-screen confirmation, with status sent to the dispatcher. (4) Works offline: saved on the device and synced in order. (5) 5-second undo. (6) Event tracking of taps and time to mark delivered.
- **What I demoted from Must → Should/Won't, and why:** Auto-advance to the next stop, retry state, optional proof and dispatcher timestamp moved to Should: they help, but a driver can complete a stop without them. Audit of the three old screens moved to Could (V2): it is a risk, so I will ask the CS lead whether anything on them is mandatory. Voice, compliance redesign (B1), Start Route (P2), AI ETAs, analytics, alerts and customer notifications are Won't (NOW), to protect the scope.
- **One thing my PRD makes explicit that a vague brief would have missed:** What happens offline and on a double tap. A tap without signal is saved on the device and never shown as "Sent", and a second tap within 1 second is ignored, so the dispatcher never sees a wrong or duplicate "delivered" status (guardrail: delivery record accuracy).
- **Where the prototype revealed a gap in my PRD logic (what I updated):** "Can't deliver" was a dead button, because the PRD only described the happy path. I added a reason sheet (No answer, Wrong address, Access blocked), a "Not delivered" confirmation with undo, and the same offline queue. Failed attempts are excluded from the time-on-task average. The reasons are placeholders until dispatchers' real codes are known.
- **My shareable prototype URL:** https://htmlpreview.github.io/?https://github.com/roymartens/pm-final-project/blob/main/04-roadmap/one-tap-delivered-prototype.html

## Caveats

- Thresholds (72 pt, 200 ms, 5 s, 1 s) are my proposals, not validated values.
- There is no baseline yet for time to mark delivered; it needs instrumenting in the pilot.
- The "current flow" in the prototype is illustrative: the real three screens are unknown.
