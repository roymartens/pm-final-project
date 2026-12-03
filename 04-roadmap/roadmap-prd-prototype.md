# Roadmap, PRD & Prototype (Module 4)

## Your strategic anchors
- **Persona (M2), who are you solving for?:** Diego, a three-year delivery driver who completes dozens of stops a day, often outdoors with his hands full. Goal: mark each stop delivered and start the next one quickly, without breaking his flow. The dispatcher is the beneficiary: a live board instead of texts.
- **Primary success metric (M3), your leading indicator:** Median time and taps to mark a stop delivered: 3 screens → 1 tap, and median time down 50% in a 4-week pilot. The time baseline still needs to be instrumented.
- **Moment of misery (M2), the specific friction blocking the goal:** At a doorstep in the rain with a package in one hand, he must tap through three screens to mark a stop delivered (BUG-2055, UXR-01), so he texts his dispatcher instead. His "Start Route" button, used about 30 times a day, is buried (BUG-2079).
- **Guardrail metric (M3), what must not drop or break:** Core Dispatch CSAT stays at 4.0 or above (drivers 4.3, coordinators 4.1), and delivery record accuracy (no wrong or missing "delivered" statuses) does not drop.

## Scan the backlog & set a human baseline
- **My instinctive “quick wins” before touching the AI (2 to 3 feature IDs + why):** One-Click Compliance Checklist, Smart Daily Report Auto-Fill, Driver Alert Notifications

## Audit, override & decide
- **Where did you override the AI? (feature + old vs. new score + why):** The AI backlog ranking matched my instincts (B6, B4, B1). The real fix, One-Tap Delivered, was not in the backlog, so I added it to the Now lane.
- **Did the AI over-value a Sales/Eng request your M2 interviews don’t support?:** No
- **Did it underweight something your M3 cohort/funnel data strongly supports?:** Yes. The core frontline action: marking a stop delivered quickly, and Start Route (30 times a day). The M3 data (time lost to workarounds up from ~9 to 31 min, 4 of 5 accounts citing complexity) supports it, but no backlog item covers it, so I added it to the Now lane.

## Generate your interactive roadmap
- **My “Now” lane (this sprint), the 2 to 3 quick wins I’ll build first:** One-Tap Delivered (P1), Start Route as primary action (P2), and baseline instrumentation plus compliance discovery (P3).

These three are my additions based on the primary metric, not backlog items. P1 is the feature scoped in the PRD. Its dispatcher side (the board showing Delivered quickly) is modelled in the prototype's "Dispatcher sees" panel.
- **What I cut, and the “no” I’m protecting the scope from:** B2, B8, B7, B5 and B10.
- **Prototype link:** https://github.com/roymartens/pm-final-project/blob/main/04-roadmap/one-tap-delivered-prototype.html (playable preview: https://htmlpreview.github.io/?https://github.com/roymartens/pm-final-project/blob/main/04-roadmap/one-tap-delivered-prototype.html). 
- **PRD:** https://github.com/roymartens/pm-final-project/blob/main/04-roadmap/prd-and-prototype.md
- **Interactive roadmap (screenshot link):** https://github.com/roymartens/pm-final-project/blob/main/04-roadmap/routelogic-velocity-roadmap.html (playable preview: https://htmlpreview.github.io/?https://github.com/roymartens/pm-final-project/blob/main/04-roadmap/routelogic-velocity-roadmap.html)
