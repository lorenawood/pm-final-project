# Velocity: Future-State Journey for Diego

**Persona:** Diego, veteran delivery driver. 30+ stops a day, phone in one hand, usually at a doorstep.
**Goal:** Log each stop in a second or two and move on without thinking about the app.
**Strategy:** Reclaim operational simplicity: strip legacy noise, make the tool fastest for everyday work.
**Value prop:** Frontline job first. Common tasks are fast; enterprise features stay, just out of the way.

> **Today's workaround:** In the rain with a package in hand, "mark delivered" takes three taps across three screens, so Diego texts his dispatcher instead and keeps a paper manifest as backup.

## Timeline

```
 ROUTE START        ON THE ROAD        AT THE DOORSTEP     END OF ROUTE
 (1)───────────────(2)────────────────(3)─────────────────(4)
 Ready to roll      Live route         One-tap drop        Clean close
 ends paper backup  ends stale routes  ends texting        ends re-keying
```

## Stages

1. **Ready to roll** (route start)
   - **User Action:** Taps Start Route from a lean home screen → on the road in seconds.
   - **Internal State:** Sees "Route saved offline" → trusts the app, leaves paper behind.
   - **Pain Point Addressed:** Surfaces buried Start Route, caches stops offline → no blank rural routes. *(BUG-2079, BUG-2050)*

2. **Live route** (on the road)
   - **User Action:** Receives push alert on dispatch reroute → turns the right way immediately.
   - **Internal State:** Trusts the on-screen route → drives without second-guessing or calling the office.
   - **Pain Point Addressed:** Reroutes land in seconds, not 15 minutes → no more driving stale routes. *(BUG-2044)*

3. **One-tap drop** (at the doorstep)
   - **User Action:** Taps once to mark delivered; photo uploads in background → done one-handed.
   - **Internal State:** Sees instant confirmation → no retakes, no doubt, no texting dispatch.
   - **Pain Point Addressed:** Replaces three-screen flow, adds upload retry queue → the texting hack becomes pointless. *(BUG-2055, BUG-2061)*

4. **Clean close** (end of route)
   - **User Action:** Completes final stop; record is already whole → nothing to reconcile.
   - **Internal State:** Owes dispatch nothing → ends the shift without texts or calls.
   - **Pain Point Addressed:** Status syncs live to dashboard → dispatchers stop re-keying drivers' messages. *(BUG-2072)*

## Competitive advantages over the manual workaround

1. **Faster than the hack:** One tap beats unlocking, opening SMS, and typing an address.
2. **One trustworthy record:** Timestamped, geotagged, photo-backed stops restore enterprise reporting accuracy.
3. **Scales across the fleet:** Zero dispatcher re-keying means one dispatcher covers more drivers.

---
*Evidence: UXR-01, 02, 06, 08, 09, 11, 12 · BUG-2044, 2050, 2055, 2061, 2072, 2079*
