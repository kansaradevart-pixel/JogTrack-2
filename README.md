# JOGTRACK

GPS jogging, running and route-planning app for Android. Kotlin, Jetpack Compose, MapLibre (OpenStreetMap data), Room.

## Build the APK

**Easiest – GitHub Actions (no local setup):** push this folder to a GitHub repo, open the *Actions* tab, run
*Build JOGTRACK APK*, then download the `jogtrack-apk` artifact. Both `app-debug.apk` and `app-release.apk`
are installable (the release build is signed with the debug key; swap in your own keystore before publishing).

**Android Studio:** open this folder, let Gradle sync, press Run (or *Build > Build APK(s)*).

**Command line (JDK 17 + Android SDK installed):**

    ./gradlew :app:testDebugUnitTest
    ./gradlew :app:assembleDebug
    # -> app/build/outputs/apk/debug/app-debug.apk

Install: copy the APK to the phone, open it, allow "install unknown apps" when asked.

## What is implemented

| Area | Details |
|---|---|
| Map | MapLibre, live blue location dot with accuracy ring, zoom/rotate/tilt/pan, recenter button, Dark / Standard / Satellite styles, scale bar, GPS accuracy badge, tap-to-select |
| Route creator | Tap to add points; **Automatic** (OSRM foot profile follows roads and paths), **Manual** (straight segments), **Freehand** (draw with your finger); Add / Move / Remove edit modes; Undo / Clear; "add my location"; Loop toggle; Save / edit / delete routes |
| Distance & markers | Distance computed from real route geometry. Start 0 KM, Marker 1..n, Finish, placed *along the geometry* (unit-tested) |
| Tracking | Foreground service (keeps recording with screen off), pause/resume/finish from the screen or notification, GPS-jitter and accuracy filtering, distance, pace, calories (uses body weight from Profile), elevation gain |
| Planned vs actual | Pick a saved route before a run: it is drawn dashed on the live map, shows "x km to go / over", and the summary shows planned vs actual |
| Screens | Home dashboard (last 7 days + recent runs), Routes, Run, Summary (Save / Discard), History, Profile |

## Configuration

* **Routing server:** `ROUTING_BASE_URL` in `app/build.gradle.kts` (default: FOSSGIS public OSRM foot profile). Public servers are for light use only; for a real release run your own OSRM/GraphHopper or use a hosted API such as OpenRouteService.
* **Map tiles:** `styleJson()` in `ui/map/JogMap.kt`. OSM's own tile server, CARTO and Esri have usage policies that do not allow heavy production traffic. Move to a tile provider (MapTiler, Stadia, self-hosted) before publishing.
* **Label fonts:** map symbol labels load glyphs from the MapLibre demo server. Host your own glyphs for production.

## Known limits

* No heart-rate display (a phone has no sensor; needs a BLE strap or Health Connect integration).
* Calories are an estimate (weight x km x 1.036).
* A finished run that is neither saved nor discarded is kept only while the app process lives.
* Satellite view has no road labels. No offline maps.
* The route is straight-line if the routing server can't be reached (a message tells the user).
* Android 14+ requires the user to grant location while the app is open to start a run.
