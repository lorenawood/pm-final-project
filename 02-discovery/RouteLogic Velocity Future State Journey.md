# RouteLogic Velocity: Future-State Journey

**Persona:** Marcus, a fleet dispatcher at a mid-size 3PL who coordinates drivers live through the shift
**Goal:** Keep every driver on the right route, with a live, accurate picture of the fleet
**Today's workaround:** A WhatsApp group is the real system; RouteLogic is updated afterwards

---

## Timeline: one shift with Velocity

```
  SHIFT START          DISRUPTION            REASSIGNMENT          WRAP-UP
  ──────●───────────────────●─────────────────────●─────────────────────●──────▶
   1. Trust the        2. Spot & decide      3. Reassign in        4. Close the
      board               in seconds            one move              loop
   "Is this live?"     "What needs me?"      "Did he get it?"      "It's all logged."
   ✔ Live statuses     ✔ Problems first      ✔ Push in seconds     ✔ No re-entry
```

---

## The 4 stages

1. **Trust the Board** *(shift start)*
   - **User Action:** Opens the dispatch view → sees every driver's true, live status.
   - **Internal State:** Confident → no need to check WhatsApp before planning the shift.
   - **Pain Point Addressed:** Stale "in progress" stops (BUG-2072, UXR-09) → a board he can trust.

2. **Spot & Decide** *(disruption hits)*
   - **User Action:** Sees late or off-route drivers flagged on the home screen → acts within seconds.
   - **Internal State:** In control → focused on decisions, not on hunting through menus.
   - **Pain Point Addressed:** Admin features crowding out dispatch work (UXR-04) → core tasks up front.

3. **Reassign in One Move** *(the decision)*
   - **User Action:** Moves stops to a new driver → the driver gets a push alert within seconds.
   - **Internal State:** Reassured by the driver's "seen" receipt → no follow-up call or WhatsApp message needed.
   - **Pain Point Addressed:** Silent 8–15 min delay (BUG-2044, UXR-02) → drivers always follow the current route.

4. **Close the Loop** *(through to end of shift)*
   - **User Action:** Watches stops turn "delivered" live → plans the next wave right away.
   - **Internal State:** Unburdened → ends the shift without re-entering the day's events.
   - **Pain Point Addressed:** WhatsApp as the real system → RouteLogic data complete and ready for reporting.

---

## 3 Competitive Advantages over the WhatsApp Workaround

1. **One source of truth** → each reassignment entered once and seen by everyone instantly.
2. **Confirmed, auditable handoffs** → no route changes lost in a busy chat.
3. **Live field data** → accurate admin reporting with no end-of-shift catch-up.

---

*Push alerts, "seen" receipts and live status sync are proposed Velocity features, not current ones. Speed targets ("within seconds") should be confirmed with engineering.*
