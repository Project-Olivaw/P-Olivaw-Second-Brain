---
title: Set up the ESP toolchain
type: playbook
status: stable
tags: [toolchain, espup, setup]
created: 2026-09-05
updated: 2026-09-05
source: [olivaw-fw/README.md]
---
# Set up the ESP toolchain

Once per machine. The classic ESP32 is Xtensa, which mainline Rust cannot target; `espup`
installs Espressif's fork as the `esp` toolchain. The firmware crates carry `rust-toolchain.toml`
pointing at it, so plain `cargo` picks it up inside those directories.

## Steps

1. `cargo install espup espflash --locked`
2. `espup install` — writes `~/export-esp.sh`.
3. `. ~/export-esp.sh` in every shell that builds firmware (or append it to `~/.zshrc`).
4. `cd olivaw-fw/olivaw-car && cargo check` — the first build compiles `core`/`alloc` for Xtensa; minutes, once.
5. Plug the DevKit in over USB; `ls /dev/cu.usbserial*` or `/dev/cu.SLAB*` should show it (CP210x/CH340 driver on macOS if not).

## Traps

- Forgetting step 3 gives `error: toolchain 'esp' is not installed` or a host-target link failure.
- The workspace root has **no** `rust-toolchain.toml` on purpose: host crates test on stable. Don't add one.

## Connections

- [[Toolchain]] — the versions this installs against
- [[Flash and monitor the car]] — next
