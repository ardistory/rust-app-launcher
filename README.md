# Game Launchpad

Native Windows game launcher written in Rust. It lets you add .exe, .bat, and .cmd games, stores a local library grid, launches selected games, and provides an explicit safe-boost candidate list.

## Safety

No process is suspended or terminated automatically. Only user-selected non-system candidates are shown for the workflow.

## Run

```bash
cargo run
```

Current version: 0.3.0
