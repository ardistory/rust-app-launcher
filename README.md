# Game Launchpad

Native Windows game launcher written in Rust. It scans folders for .exe games, stores a local library, launches selected games, and provides an explicit safe-boost candidate list.

## Safety

No process is suspended or terminated automatically. Only user-selected non-system candidates are shown for the boost workflow. Review every candidate before enabling any process optimization.

## Run

```bash
cargo run
```

Current version: 0.2.0
