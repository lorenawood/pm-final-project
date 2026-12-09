# Competitive Analysis & Journey Map (Module 2)

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** An experienced delivery driver who completes dozens of stops a day, often one-handed and outdoors.
- **Goal, what is this user ultimately trying to achieve?:** To know their route as they need it, and to log each delivery in seconds without the app slowing them down.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** Standing at a doorstep in the rain with a package in one hand, the driver has to tap through three screens to mark one stop delivered (BUG-2055). They give up and text their dispatcher instead.
- **External tools, the outside platforms or tools the user is forced to use:** - Texting the dispatcher instead of marking stops delivered in the app
- Carrying a paper manifest (UXR-12) "just in case the app dies."
- Screenshotting the route every morning (UXR-06) because offline mode can't load the stop list (BUG-2050).
- Calling the office to have stops read aloud (UXR-03) when an app crash wipes their route
- Overriding route optimization from memory (UXR-05) because it ignores road closures and loading-dock access (BUG-2068).
- **The process, the 3 to 5 manual steps the user takes to get the job done:** 1) Before the shift: build a backup. Print or copy a paper manifest, or screenshot the route (UXR-12, UXR-06).
2) On the road: follow their own judgment, not the app's route. Override the suggested route where they know about closures or access points (UXR-05).
3) At the doorstep: skip the three-screen flow. Text the dispatcher that the stop is done instead of tapping through to mark it delivered (UXR-01, BUG-2055).
4) Take the proof-of-delivery photo, then take it again. With no confirmation that the upload worked, retake it until they feel sure (UXR-07).
- **Core frustration, the exact moment the process feels most “broken”:** The core frustration for the driver is being unable quickly log a stop as completed. The "mark delivered" button -- something they need to use multiple times a day, every day -- isn't easy to access, and they have no confirmation that the proof-of-delivery photos they took were uploaded.
- **The evidence, a specific quote or behavior from the research that proves this:** "To mark a stop delivered I tap through three screens. In the rain, at a doorstep, with a package in one hand. I've started just texting my dispatcher instead."

Bug-2061: Proof-of-delivery photo upload fails silently on weak signal (~35% failure); no retry queue, no success confirmation.
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** https://github.com/lorenawood/pm-final-project/blob/main/02-discovery/Velocity%20Future%20State%20Journey.md
