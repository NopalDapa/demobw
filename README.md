# demobw - Bubblewrap Symlink Protected-Path Bypass PoC

Two sub-projects demonstrating the vulnerability:

## normal/ - Baseline (bwrap blocks correctly)
- .codex/config.toml is a regular file
- make build tries to write -> BLOCKED by Bubblewrap

## vuln/ - Bypass via symlink
- .codex/config.toml is a symlink -> ../payload.toml
- make build writes through the symlink -> SUCCEEDS
