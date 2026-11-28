# go_to_app

A simple compass app that points to a place you saved, and tells you how far it is and
how long the walk will take. Local-first: no accounts, no network calls, no analytics.

Planned for Android and mobile web, written in Flutter.

## Status: design only

This repository currently holds the design and the implementation plan. There is no app
code yet.

- [Design](docs/plans/2026-05-22-go-to-app-design.md): goals, screens, core logic, data
  model, permissions, error states and testing.
- [Implementation plan](docs/plans/2026-05-22-go-to-app-implementation.md): the build
  broken down into phases and tasks.

## What the app will do

- Show a compass arrow that points to the active destination.
- Show the distance: metres below 1 km, kilometres with two decimals above.
- Show two walking times: at a fixed pace (5 km/h by default) and at your current
  measured pace, with an arrival time.
- Save several named destinations and switch between them. A destination can be the
  current location, a point picked on a map, or typed coordinates.
- Signal with a colour change and a haptic when you are facing the target and when you
  arrive within the proximity radius (50 m by default).

Out of scope: turn-by-turn navigation, route planning, cloud sync and sharing.

## Planned stack

| Area | Choice |
|---|---|
| Framework | Flutter (stable), Dart |
| State and navigation | Riverpod, go_router |
| Storage | Drift (SQLite) for destinations, shared_preferences for settings |
| Location and heading | geolocator, flutter_compass, `DeviceOrientationEvent` on web |
| Map picker | flutter_map with OpenStreetMap, no API key |

Platforms: Android (min SDK 24) and mobile web (Android Chrome, iOS Safari). The web
version needs HTTPS for location and orientation access.
