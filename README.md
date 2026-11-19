# Paol0B

Senior software developer. I mostly write C#/.NET, Rust and Kotlin, plus some C and Zig.

## Upstream contributions

- **Linux kernel**:
  - [perf: fix PERF_EVENT_IOC_REFRESH for tracepoints and breakpoints](https://lore.kernel.org/all/20261103130732.764081-1-paolobertinetti200f4@proton.me/), regression since 6.17 that broke async-profiler; merged for 7.4 ([tracepoints](https://github.com/torvalds/linux/commit/fb3f6b21b04f), [breakpoints](https://github.com/torvalds/linux/commit/6bea5e29daf1)), tagged for stable
  - [ublk: hold RCU read lock in ublk_try_buf_match()](https://github.com/torvalds/linux/commit/aaf49023041b), fix for a syzbot report, merged for 7.4, queued for 7.3 stable
- **Home Assistant**: [SmartThings: refresh the OAuth token while the entry is loaded](https://github.com/home-assistant/core/pull/189569), fix for entities freezing on their last state once the 24 hour token expired
- **uutils/coreutils**: [comm: fix stdout handling for lossy UTF-8 output](https://github.com/uutils/coreutils/pull/10206), [sort: add locale-based collation](https://github.com/uutils/coreutils/pull/10481)

## Projects

- [AzureDevOps](https://github.com/Paol0B/AzureDevOps): pull requests, work items and pipelines inside JetBrains IDEs. 26k+ downloads on the [JetBrains Marketplace](https://plugins.jetbrains.com/plugin/28889-azure-devops-integration). Kotlin.
- [Argon2Sharp](https://github.com/Paol0B/Argon2Sharp): Argon2 (RFC 9106) for .NET with a Rust core. 15k+ downloads on [NuGet](https://www.nuget.org/packages/Argon2Sharp). C#, Rust.
- [ha-sannce](https://github.com/Paol0B/ha-sannce) and [sannce-aio](https://github.com/Paol0B/sannce-aio): Home Assistant integration and asyncio library for SANNCE/Tiandy IP cameras, LAN only. Available in the [HACS](https://hacs.xyz) default store. Python.
- [Rchat](https://github.com/Paol0B/Rchat): end-to-end encrypted terminal chat. Rust.
- [zs](https://github.com/Paol0B/zs): fuzzy file search. Zig.
- [SSHoneyC](https://github.com/Paol0B/SSHoneyC): SSH honeypot. C.
