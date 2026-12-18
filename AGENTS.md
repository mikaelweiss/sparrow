# Sparrow

A Swift web platform: SwiftUI-like views on the server render to HTML/CSS, with a LiveView-style model (server-side state in actors, a persistent WebSocket per user, DOM diffs patched by a small client JS runtime). Developers write zero CSS and never touch the JS runtime or Hummingbird directly.

- Specs live in `specs/` (index: `specs/README.md`). Read the relevant spec before implementing a feature.
- `./dev.sh`: build the CLI and serve the dev app in `dev/` (run `./dev-setup.sh` once first). Library changes are picked up via path dependency.
- `./docs.sh`: build and serve the docs site in `docs/`, which is itself a Sparrow app.
- `swift test`: tests use Swift Testing (`import Testing`), not XCTest.
- More dev-loop detail in `DEVELOPMENT.md`.
