# Velocity: Future-State Driver Journey

**Persona:** The Doorstep Driver, an experienced delivery driver completing dozens of stops a day, often one-handed and outdoors.
**Goal:** Know the route when it's needed and log each delivery in seconds.
**Strategy:** Reclaim operational simplicity by stripping away legacy noise so the tool is the fastest way to do everyday work.
**Value Prop:** Velocity puts the frontline job first. The most common, time-sensitive tasks are fast, and enterprise management features stay in the product but out of the way of daily work.

---

## Timeline at a Glance

```
  START OF SHIFT         ON THE ROAD            AT THE DOORSTEP        END OF SHIFT
  ───────●──────────────────────●──────────────────────●──────────────────────●───────▶
  1. ROUTE READY         2. STAY ON COURSE      3. ONE-TAP COMPLETE    4. CLEAN HAND-OFF

  Route is the home      Reassignments arrive   One tap + photo,       Every stop already
  screen, cached         by push alert; local   confirmed "Saved"      synced; nothing to
  for offline use        overrides remembered   instantly              text or reconcile

  RETIRES:               RETIRES:               RETIRES:               RETIRES:
  paper manifest,        stale routes,          texting dispatch,      end-of-day calls,
  morning screenshots    daily re-correcting    photo retakes          stale dashboard
```

---

## The Four Stages

### 1. Route Ready (Start of Shift)
- **User Action:** Opens app; today's route is the home screen → no menu hunting.
- **Internal State:** Confident before leaving the depot → no paper manifest or screenshot needed.
- **Pain Point Addressed:** Stop list cached offline on load → dead zones never blank the route.

*Evidence: BUG-2050, BUG-2079, UXR-06, UXR-11, UXR-12*

### 2. Stay on Course (On the Road)
- **User Action:** Gets a push alert when dispatch reassigns → turns before going the wrong way.
- **Internal State:** Trusts the route on screen → stops second-guessing and overriding from memory.
- **Pain Point Addressed:** Changes arrive immediately; local overrides saved → no repeating the same corrections every day.

*Evidence: BUG-2044, BUG-2068, UXR-02, UXR-05*

### 3. One-Tap Complete (At the Doorstep)
- **User Action:** Taps "Delivered" once and takes the photo → stop closed while still holding the package.
- **Internal State:** Sees an instant "Saved" confirmation → takes one photo and moves on.
- **Pain Point Addressed:** Three screens become one tap; photos queue and retry → no silent failures.

*Evidence: BUG-2055, BUG-2061, UXR-01, UXR-07*

### 4. Clean Hand-off (End of Shift)
- **User Action:** Finishes the last stop and leaves → nothing to text, call or reconcile.
- **Internal State:** Done means done → no lingering "did that save?" doubt.
- **Pain Point Addressed:** Completions sync live → dispatcher board and admin reports stay accurate.

*Evidence: BUG-2072, UXR-09, UXR-10*

---

## Competitive Advantages Over the Manual Workaround

1. **One source of truth.** A single record replaces texts, paper and screenshots, and dispatch and reports see the same data.
2. **Faster than the workaround.** One tap beats texting dispatch, which means switching apps, typing and waiting for a reply. One photo, confirmed, replaces repeated retakes.
3. **Proof that holds up.** Confirmed photos and saved local knowledge survive disputes, shift changes and staff turnover.

---

*Note: the future-state targets in this journey ("immediately," "instant," "one tap") are design goals and haven't been validated. The evidence references point to the current-state pain each stage addresses.*
