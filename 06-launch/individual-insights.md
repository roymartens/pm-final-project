# Individual Insights: Development Process

> Module 6 · Launch Impactful GTM Plans, ★ Deliverable 6 (reflection)
>
> _The personal reflection that closes your final project._

## Friction points

_The biggest technical or strategic challenge you faced while developing your product concept._

The hardest part was getting oriented. Each exercise meant moving between several links, so working out what to do took as long as doing it. Once I knew the case well, in the last two days, I could steer it. The clearest example was the compliance detail: I assumed proof of delivery was part of Diego's flow, but the research did not show that. Catching it meant going back to the evidence, labelling it as an open question, and modelling proof separately in the prototype.

## Key learnings

_A few surprising discoveries or insights you gained from the course overall._

1. Simplicity is a scope decision, not design polish. The fix was cutting a three-screen flow to one tap while keeping enterprise depth available but out of the way. Saying no (B2, B5, B7, B8, B10) mattered as much as what I built.
2. The edge cases are the product. Stress-testing the happy path showed what a one-tap flow can hide: the offline stop list is not cached (BUG-2050), a crash loses the route (BUG-2031), and a failed proof upload can sit behind a "Delivered" status. A fast flow that fails silently is worse than a slow one.
3. Know what is data and what is assumption. I kept finding plausible detail I had not verified, and challenging it paid off. I assumed proof of delivery was part of Diego's flow (compliance), but the research did not show it, so I labelled it an open question and modelled it separately. Likewise, the 14.6 min and 31 min figures are coordinator-side while the persona is a driver, and my thresholds (30/10 decision rule, 5 s board update) are proposals until a pilot tests them.

## Aha! moment

_Your main "aha" moment during the project process._

The brief pointed at dispatchers, and the backlog offered scored features. But when I traced the research, the driver was the one who couldn't report from the doorstep (three screens, in the rain), and that left the dispatcher blind. The AI-scored backlog ranked what already existed. My "Now" lane came from the persona and the metric: One-Tap Delivered, Start Route as the primary action, and baseline instrumentation. None of those were backlog items.

It changed how I work. I now ask "who is stuck, and whose problem is it really?" before "which feature scores highest?" (root cause analysis). Then I protect the fix by cutting everything that doesn't serve it (B2, B5, B7, B8, B10).
