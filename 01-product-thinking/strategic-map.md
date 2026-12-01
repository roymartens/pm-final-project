# Strategic Discovery Map (Module 1)

## Responses
- **Write one feature from the map that, if an engineer asked “why is this a priority for our 12-week roadmap?”, you honestly could not give a strategic answer for.:** Badges, challenges, friends and a virtual pet or plant.
- **Write one feature that looks “correct” for the app but has zero strategic weight, you have no idea if it helps the company make money or whether a single user actually asked for it.:** non-annoying reminders
- **Compare V3 to your Step 1 baseline. What changed, and is the output objectively better, did the AI get smarter, or did your added PM knowledge (JTBD, effort/impact, retention) force it to be useful?:** V3 more towards working to a solution
- **Key takeaway: how does this prove the PM’s role is to think while the AI’s role is to execute?:** AI to support in getting to understand the problem


---

## RouteLogic Velocity: Strategy Map

For dispatchers and fleet coordinators: make it easier to spot and resolve live delivery issues, while keeping enterprise depth available. Arrows show cause → effect. Items marked ⚡ are strategic tensions to debate. An interactive version is in [strategic-map-velocity.html](strategic-map-velocity.html) (download and open in a browser).

```mermaid
flowchart BT
  subgraph L["Learning & Growth"]
    L1["Instrument usage & workarounds"]
    L2["Build offline-first, event-driven platform"]
    L3["⚡ Govern feature growth (one in, one out)"]
    L4["Run continuous frontline research"]
  end
  subgraph P["Internal Processes"]
    P1["Make core actions one tap"]
    P2["Real-time sync with acknowledgement"]
    P3["Crash-proof, offline-first app"]
    P4["⚡ Role-based Velocity mode (hide, don't delete)"]
    P5["Capture local routing knowledge"]
  end
  subgraph C["Customer"]
    C1["Dispatchers resolve live issues faster"]
    C2["Drivers finish core actions in seconds"]
    C3["RouteLogic is the single source of truth"]
    C4["Admins keep full enterprise capability"]
  end
  subgraph F["Financial"]
    F1["Protect largest-account renewal"]
    F2["⚡ Grow frontline-seat revenue"]
    F3["Defend enterprise suite value"]
  end
  L1 --> P4 & P1
  L2 --> P2 & P3
  L3 --> P4
  L4 --> P5 & P1
  P1 --> C2
  P3 --> C2 & C3
  P2 --> C1 & C3
  P5 --> C1
  P4 --> C2 & C4
  C1 --> F1
  C2 --> F1 & F2
  C3 --> F1 & F2
  C4 --> F3
```

### Objectives and KPIs

| Layer | Objective | KPI / evidence |
|---|---|---|
| Financial | Protect largest-account renewal | Renewal won; trial converted |
| Financial | ⚡ Grow frontline-seat revenue | Active frontline seats, ARR |
| Financial | Defend enterprise suite value | Enterprise retention, upsell |
| Customer | Dispatchers resolve live issues faster | Time-to-resolve exception |
| Customer | Drivers finish core actions in seconds | Taps and seconds to Start / Deliver |
| Customer | RouteLogic is the single source of truth | Workaround rate (paper, chat) |
| Customer | Admins keep full enterprise capability | Admin CSAT, zero feature loss |
| Internal | Make core actions one tap | BUG-2055 / 2079 |
| Internal | Real-time sync with acknowledgement | BUG-2044 / 2072; p95 < 5s |
| Internal | Crash-proof, offline-first app | BUG-2031 / 2050 / 2061 |
| Internal | ⚡ Role-based Velocity mode | Enterprise modules opt-in |
| Internal | Capture local routing knowledge | Saved overrides; BUG-2068 |
| Learning | Instrument usage and workarounds | Validate the "5%" claim |
| Learning | Build offline-first, event-driven platform | Sync and local data layer |
| Learning | ⚡ Govern feature growth | Prune / hide policy |
| Learning | Run continuous frontline research | Ride-alongs, per segment |

### Strategic tensions
- **Hide, don't delete** adds permanent config and maintenance cost. Who owns the default view?
- **Governing feature growth** may collide with enterprise contracts and upsell paths.
- **Frontline-seat revenue** risks cannibalising full-price seats, and charging for reliability would hurt trust.
