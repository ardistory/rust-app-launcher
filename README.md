# Game Launchpad

Native Windows game launcher written in Rust. It adds .exe, .bat, and .cmd games to a visual library, launches them with an opt-in process boost profile, and shows honest launch telemetry.

## Features

- Direct game picker for .exe, .bat, and .cmd files
- Grid library with executable type markers
- Separate Safe Boost settings window
- Opt-in Windows thread suspension and automatic resume
- Animated launch progress and running session timer
- FPS telemetry status is intentionally honest: real FPS requires PresentMon or a graphics telemetry provider and is not fabricated by this launcher

## Safety

Boost is opt-in. The app suspends selected process threads only while the game is running and resumes them on exit or launch failure. Critical Windows processes are excluded. No process is terminated.

## Run

```bash
cargo run
```

Current version: 0.5.0
