<div align="center">

# remio-core

**The shared Rust cores of [remio](https://github.com/lufigo/remio).**

One implementation of the calendar rules and of the notes document, compiled to WebAssembly for the server and the
web app and to native libraries for Android and Apple, plus the test vectors every implementation must pass.

[remio](https://github.com/lufigo/remio) ·
[remio-android](https://github.com/lufigo/remio-android) ·
[remio-apple](https://github.com/lufigo/remio-apple) ·
[Documentation](https://lufigo.github.io/remio/docs/en/)

[![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-blue)](LICENSE)
[![Rust 1.100.1](https://img.shields.io/badge/rust-1.100.1-orange)](cal-core/rust-toolchain.toml)

</div>

## What is inside

| Folder | Crate | What it does | Used by |
|---|---|---|---|
| [`cal-core/`](cal-core) | `cal_core` | Calendar: time zones, recurrence (RRULE, RDATE, EXDATE, overrides), rules described in words, iCalendar import and export, public holidays | server and web (WebAssembly), Android and Apple (UniFFI) |
| [`yrs-bridge/`](yrs-bridge) | `yrs_bridge` | A thin [UniFFI](https://mozilla.github.io/uniffi-rs/) wrapper over [Yrs](https://github.com/y-crdt/y-crdt), the Rust port of Yjs: the notes document in the same layout as the web editor (Tiptap), text formatting and positions for live cursors | Android and Apple |
| [`vectors/`](vectors) | | Test vectors shared across languages: `sync.json` (hybrid logical clocks, fractional ordering keys) | server (TypeScript), Android (Kotlin), Apple (Swift) |

Recurrence vectors live next to the crate in `cal-core/tests/vectors/`, iCalendar samples from Apple, Google and
Outlook in `cal-core/tests/ics/`, and a document written by real Yjs in `yrs-bridge/tests/vector1.json`.

## Why one core

Recurrence, time zones and collaborative text are easy to get subtly different in three languages. remio keeps one
implementation of each, so a repeating event expands to the same occurrences on the server, in the browser, on a phone
and on a Mac, and a note edited on Android merges exactly as it does on the web.

## How the other repositories use it

Every consumer includes this repository as a git submodule at `remio-core/`, pinned to a commit:

| Consumer | Build |
|---|---|
| [remio](https://github.com/lufigo/remio) (server and web) | `cal-core/tools/build-wasm.sh` builds `pkg/node` and `pkg/web`; the Docker image builds them itself |
| [remio-android](https://github.com/lufigo/remio-android) | Gradle runs `cargo` through `cargo-ndk` for `aarch64` and `x86_64` and generates the Kotlin bindings |
| [remio-apple](https://github.com/lufigo/remio-apple) | `Tools/build-rust.sh` builds one XCFramework from both crates and generates the Swift bindings |

A change here reaches the apps only when a consumer moves its submodule (`git -C remio-core pull`, then a commit of the
new pointer). Dependabot proposes that weekly.

## Development

The Rust version is pinned in each crate's `rust-toolchain.toml`; rustup installs it on first use.

```bash
(cd cal-core && cargo test --locked)
(cd yrs-bridge && cargo test --locked)
```

The WebAssembly build of the calendar core needs `wasm-bindgen-cli` of the same version as in `Cargo.lock`.
With `wasm-opt` (Binaryen) on the `PATH` the output is also optimized.

```bash
cargo install wasm-bindgen-cli --version 0.2.130 --locked
cal-core/tools/build-wasm.sh
```

`cal_core` features: `wasm` (WebAssembly for the web and Node), `uniffi` (native library), `bindgen` (the
`uniffi-bindgen` binary that generates the bindings).

**Rules**
- Change `Cargo.lock` or the Rust version only on purpose: the release builds of every app depend on them.
- Every change of a rule comes with a vector or a test, since three languages rely on the same answers.
- After a change, run the tests of the consumers too, at least of the app you touched.

## License

[GNU Affero General Public License v3.0](LICENSE) (`AGPL-3.0-only`) with the [exception](LICENSE-EXCEPTION.md) used by
all of remio. Project documentation and decisions are in [lufigo/remio](https://github.com/lufigo/remio).
