---
title: Secrets never in git
type: principle
status: stable
tags: [secrets, wifi, mqtt]
created: 2026-09-05
updated: 2026-09-05
source: [olivaw-fw/olivaw-car/build.rs]
---
# Secrets never in git

Wi-Fi and broker credentials are baked in at build time from a gitignored file.

**`secrets.toml` → `build.rs` → `env!()`; the example file is committed, the real one never.**

## Why — what it cost to learn

A password in `config.rs` or in `.cargo/config.toml` gets committed the first time someone is tired. The build script reads a gitignored file, defaults to empty strings so CI still compiles, and the uplink refuses to start with an empty SSID and logs why.

## Connections

- [[Flash and monitor the car]] — where the file is created
