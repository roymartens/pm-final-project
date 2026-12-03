# Competitive Analysis & Journey Map (Module 2)

## Responses
- **Role, who are you solving for? (the specific user segment or profile):**  
  Delivery Driver: A three-year driver who completes dozens of stops a day, often outdoors with his hands full.
- **Goal, what is this user ultimately trying to achieve?:**  
  Mark each stop delivered and start the next one quickly, without breaking his flow.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:**  
  At a doorstep in the rain with a package in one hand, he must tap through three screens to mark a stop delivered (BUG-2055), so he texts his dispatcher instead. His "start route" button, used 30 times a day, is buried under features he has never touched.
- **External tools, the outside platforms or tools the user is forced to use:**  
  **Text messages to his dispatcher** to report a stop as delivered (UXR-01).
- **Paper manifest** kept "just in case the app dies" (UXR-12: 5 of 7 drivers do this).
- **Screenshots of his route** each morning as an offline backup (UXR-06, a rural-route driver; likely also used by Diego-type drivers).
- **Phone calls to the office** to read out stops after a crash (UXR-03).
- **Repeated photo retakes**, because upload fails silently (UXR-07).
- **The process, the 3 to 5 manual steps the user takes to get the job done:**  
  1. Arrives at the doorstep, package in one hand, in the rain.
2. Hands the package over and, on stops that require proof, takes a photo (to validate: which stops require proof, and how it fits the three screens).
3. Sees that RouteLogic needs 3 taps across 3 screens to mark the stop delivered (BUG-2055).
4. Skips it and texts the dispatcher: "delivered."
5. Moves on to the next stop, possibly still needing to find the buried "Start Route" (BUG-2079).
6. The dispatcher reads the text and updates the board by hand, or doesn't.
- **Core frustration, the exact moment the process feels most “broken”:**  
  **Double entry.** Typing a text with one hand takes as long as the 3 taps. The dispatcher then re-keys the information.
- **The record is wrong.** RouteLogic still says "in progress", so the system of record lags reality. That is the "in progress for an hour" problem (UXR-09).
- **The proof may go missing (to validate).** If the photo and timestamp don't attach to the stop, that hurts compliance and disputes. The research shows silent upload failures (UXR-07) but not yet how often proof is lost.
- **It scales badly.** Dozens of stops per driver, multiplied across a fleet, turns one dispatcher into a human relay.
- **Safety and focus.** Typing in the rain with a package in hand is slower and riskier than one tap.

At core: **Standing at a doorstep in the rain, package in one hand, needing to confirm "delivered" and finding it takes three taps across three screens.** The task he does dozens of times a day is the one the app makes hardest, at the moment he has the least free attention and the fewest free hands. So he drops the app and texts his dispatcher.
- **The evidence, a specific quote or behavior from the research that proves this:**  
  "To mark a stop delivered I tap through three screens. In the rain, at a doorstep, with a package in one hand. I've started just texting my dispatcher instead."

- **BUG-2055 (High):**  
  "Mark delivered" requires 3 taps across 3 screens, with no single-tap completion. It is logged as the *top frontline complaint* and as the driver of off-platform workarounds.
- **UXR-11 (driver, 6 yrs):**  
  "The 'start route' I use 30 times a day is now buried under features I've never touched." This is the same pattern at the start of the day (BUG-2079: core actions 2–3 levels deep).
- **UXR-12 (focus group):**  
  All seven drivers said speed of core actions matters more than any new feature, and five of seven carry a paper manifest "just in case the app dies."
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):**  
  https://github.com/roymartens/pm-final-project/blob/main/02-discovery/diego-future-state-journey.html
