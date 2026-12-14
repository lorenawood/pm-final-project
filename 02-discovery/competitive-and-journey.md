# Competitive Analysis & Journey Map (Module 2)

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** A fleet dispatcher at a mid-size 3PL who coordinates drivers live and reassigns routes as conditions change through the shift.
- **Goal, what is this user ultimately trying to achieve?:** To keep every driver on the right route and see a live, accurate picture of the fleet so he can make decisions in minutes, not hours.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** When he reassigns a route, the driver doesn't see it for 8–15 minutes and gets no notification, so the driver has already gone the wrong way (BUG-2044, UXR-02). Meanwhile his dashboard shows stops as "in progress" that were delivered up to an hour ago (BUG-2072, UXR-09). He "can't trust the board," so his team runs the real operation in a WhatsApp group, and RouteLogic is only updated afterwards.
- **External tools, the outside platforms or tools the user is forced to use:** - WhatsApp groups to manage dispatches
- Inbound texts to know deliveries have been completed
- Calling drivers to read routes over the phone after the app crashes
- **The process, the 3 to 5 manual steps the user takes to get the job done:** 1) Reassign in RouteLogic. Marcus makes the route change in the system, because it's the official record and the admin reporting depends on it.
2) Duplicate it in WhatsApp. He immediately posts the same change in the group ("Diego, skip Elm St, go to the depot first"), because the app will take 8–15 minutes to show it and won't notify the driver (BUG-2044).
3) Watch for acknowledgement. He checks WhatsApp for a reply. If none comes, he calls the driver, because a driver who hasn't seen the message is still heading the wrong way.
4) Ignore the dashboard for live status. Since stops show as "in progress" up to an hour after delivery (BUG-2072), he builds his picture of the fleet from incoming texts and WhatsApp messages instead (UXR-01, UXR-09).
5) Act as the backup when the app fails. When a driver's app crashes and loses the route (BUG-2031), Marcus stops coordinating and reads the remaining stops aloud over the phone, about 20 minutes per incident (UXR-03).
- **Core frustration, the exact moment the process feels most “broken”:** The core frustration for the fleet coordinator is his inability to use RouteLogic to communicate with his drivers in real time. When he updates a route, drivers don't know, so he has to waste time calling them. When a driver finishes a stop, he has no idea, so he can't tell if they're making progress or not.
- **The evidence, a specific quote or behavior from the research that proves this:** (UXR-02, fleet dispatcher, mid-size 3PL): "I reassign a route and the driver doesn't see it for ten, fifteen minutes. By then they've driven the wrong way. We keep a WhatsApp group as the real system."

(UXR-09, night-shift dispatcher): "I can't trust the board."

(BUG-2044, Critical): Reassignments take 8–15 minutes to reach the driver app, with no push notification on route change.
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** https://github.com/lorenawood/pm-final-project/blob/main/02-discovery/RouteLogic%20Velocity%20Future%20State%20Journey.md
