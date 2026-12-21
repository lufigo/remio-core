# remio-core

Rust cores shared by every part of [remio](https://github.com/lufigo/remio). The server, the web app,
[remio-apple](https://github.com/lufigo/remio-apple) and [remio-android](https://github.com/lufigo/remio-android)
include this repository as a git submodule at `remio-core/`, pinned to a commit.

| Folder | What it is |
|---|---|
| `cal-core/` | Calendar: recurrence, time zones, iCalendar, public holidays. WebAssembly for the server and web, UniFFI for Android and Apple (D-098). |
| `yrs-bridge/` | Yjs (Yrs) for notes through UniFFI, used by Android and Apple (D-064, D-076). |
| `vectors/` | Test vectors every implementation must agree on: `sync.json` (HLC, fractional keys). Recurrence vectors are in `cal-core/tests/vectors/`. |

Tests: `cd cal-core && cargo test --locked`, `cd yrs-bridge && cargo test --locked`. The Rust version is pinned in each
crate's `rust-toolchain.toml`; change `Cargo.lock` or the toolchain only on purpose.

A change here reaches the other repositories only when they move the submodule (`git -C remio-core pull`, then commit
the new pointer). Decisions and project documentation live in the main repository, [lufigo/remio](https://github.com/lufigo/remio).

License: AGPL-3.0 with the exception in `LICENSE-EXCEPTION.md`.
