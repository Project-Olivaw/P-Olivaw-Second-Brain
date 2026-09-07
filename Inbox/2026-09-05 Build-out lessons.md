---
title: 2026-09-05 Build-out lessons
type: note
status: draft
tags: [inbox, lessons]
created: 2026-09-05
updated: 2026-09-05
---
# 2026-09-05 Build-out lessons

Raw, from the session that built phases 1–6 (all without hardware). Compiled where marked; the rest wait for a home.

- **Xtensa link:** esp-radio's blobs need `rustflags = ["-C", "link-arg=-Wl,-Tlinkall.x", "-C", "link-arg=-nostartfiles"]`; without `-Tlinkall.x` you get hundreds of "windowed longcall crosses 1GB boundary" lines and undefined `_rtc_*`/`__stack_chk_guard`. → compiled into [[Firmware task model]].
- **embassy-executor 0.10:** `#[task] fn` constructors return `Result<SpawnToken>`; `Spawner::must_spawn` is gone; `spawn` is infallible. → [[Firmware task model]].
- **esp-radio 1.0.0-beta.0 has no `smoltcp` feature and no public `init()`**; the scheduler comes from `esp_rtos::start(timg0.timer0, sw_int.software_interrupt0)` before any radio init. → [[Toolchain]].
- **`heap_allocator!` expands to `unsafe`**; keep the binary at `unsafe_code = "deny"` with one `#[allow]` on `heap::init`.
- **esp-backtrace 0.19 pins esp-println ^0.17**, so 0.18 does not resolve. → [[Toolchain]].
- **TrouBLE `[u8; N]` characteristics are variable-length** (MIN 0, MAX N): a 9-byte drive frame into a `[u8; 20]` is accepted; `w.data()` is the raw write. → [[Firmware task model]].
- **StationConfig password:** `with_password(String)` exists in beta.0 (builder_lite `reference` only changes the getter).
- **`cargo build --examples` does not rebuild the bin** — a smoke test ran a stale hub for ten minutes.
- **Recordings cut mid-write:** the reader must tolerate a truncated last record (it now does).
- **axum 0.8 routes are `/{id}`**, not `/:id`.
- **Expo 57 ESLint (react-hooks 7)** rejects `Date.now()` in render (`purity`), refs written during render (`refs`) and components defined inside render (`static-components`). Hoist components; use a ticking `useNow()`; read Zustand with `getState()` from rAF loops.
- **TypeScript 6 deprecates `baseUrl`**; use `paths` relative to the tsconfig.
- **The Grisú contrast test caught two light-scheme tokens** (accent-on-white 3.9, warn-on-paper 2.8); compute WCAG ratios before choosing a hex.
- **rumqttd 0.20** config is easiest built as a TOML string and `toml::from_str::<rumqttd::Config>`; v5 and v4 listeners are separate maps.
- **2026-09-07 first flash on hardware:** boot clean, BLE advertising in < 1 s, 107 KB heap free after BLE init. A floating GPIO34 read 0 mV (not noise), so the "unwired divider" guard is the right shape. macOS bash 3.2 treats an empty array as unbound under `set -u`; scripts avoid arrays.
- **olivaw-slam** has no odometry input at the `Slam` level, but `ScanToMapMatcher::match_scan` takes an initial guess — the hook for an odometry prior. → [[Roadmap]].
