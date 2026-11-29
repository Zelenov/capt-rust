# capt-rust — agent guide

This file is what an agent needs to build, test and ship capt-rust without a human in the loop.

## Layout

- `captions/` — the `captions` crate (crates.io): `Word`, `cues` (the layout rules: words → cues), the
  writers (`srt`, `vtt`, `ass`, `premiere`, `sbv`, `lrc`, `transcript`, `ttml`, `adr`, `ytt`), `capt` (the
  CAPT format). No network, no ffmpeg, nothing about a speech provider. Unit tests in `captions/tests/`.
- `captions-wasm/` — `captions` compiled to WebAssembly (an npm package, not on crates.io); its own Cargo
  workspace (a size profile of its own). Its version always equals `captions`' (CI checks).
  `tests/node.rs` runs under `wasm-pack test --node`; `tests/cases/mod.rs` lists the render cases and
  `tests/expected/` holds their files. `BLESS=1 wasm-pack test --node` rewrites `tests/expected/`.
- `tests/fixtures/` — the CAPT files (`dialog.capt`, `marks.capt`) and `dialog.srt` the wasm tests read;
  copies of sonisub's fixtures, which are real Soniox output.
- `docs/capt.md` — the CAPT format specification. `docs/design/` — design notes (created with the first one).
- `.claude/skills/` — project skills (nightly, review-gate, readme, create-release-version).
- `version.md` — release notes; its first line `# X.Y.Z` is the version and must equal `version` in
  `captions/Cargo.toml` and `captions-wasm/Cargo.toml` (`release.yml` checks). A change to it on `main`
  makes a GitHub release `vX.Y.Z` with `captions-wasm-X.Y.Z.tgz`, then publishes `captions` to
  crates.io (`.github/workflows/release.yml`). **A crates.io version can never be replaced**, and
  `release.yml` fails when `captions/src` differs from that version on crates.io: any change to
  `captions/src` needs a new version. To pause a release PR, convert it to a draft.

Versions: third number for fixes, second for features or a breaking change (0.x).

## Commands

What CI runs (`.github/workflows/ci.yml`):

```sh
cargo fmt --all -- --check
cargo clippy --all-targets --locked -- -D warnings
cargo test --locked
cd captions-wasm
cargo fmt -- --check
cargo clippy --all-targets --locked --target wasm32-unknown-unknown -- -D warnings
wasm-pack test --node -- --locked
wasm-pack build --release --target web -- --locked && wasm-pack pack
```

`release.yml` also runs `cargo test --release --locked` on Windows, Linux and macOS.

The Rust toolchain is pinned in `rust-toolchain.toml`; updating it is its own PR. Formatting follows
`rustfmt.toml`.

## Autonomous work

Features are GitHub issues in `Zelenov/capt-rust`. The unattended pipeline — picking an issue,
implementing it, independent review, CI, merge and release — is `.claude/skills/nightly/SKILL.md`.
Reviewers follow `.claude/skills/review-gate/SKILL.md`. User-facing text follows
`.claude/skills/readme/SKILL.md`.

The issue is the request. Do exactly what the issue asks (the agent's design notes only fill in
details), nothing beyond it. Ideas of your own become new issues labelled `idea`, never extra code
in the current PR.

## Consumers

- **sonisub** (`Zelenov/sonisub`) uses `captions` from crates.io (`captions = "0.3.1"` in its
  `Cargo.toml`, re-exported as `sonisub::captions`) and keeps a copy of `captions-wasm/tests/cases` and
  `tests/expected` in `tests/render/`, checked against `sonisub render`. Its golden tests on real
  Soniox transcripts (`tests/formats.rs`, `tests/outputs.rs`) are the end-to-end check of `captions`.
- **frename-web** installs `captions-wasm` from this repository's release URL (`package.json`).

A breaking API change (a removed or renamed public item, a changed signature, a new field in a public
struct callers build, a changed enum) bumps the minor version and is described in `version.md`
(`## Changed`, what callers must change).

Every release moves sonisub to it, in the same session, once the version is on crates.io: set
`captions = "X.Y.Z"` in sonisub's `Cargo.toml`, `cargo update -p captions`, copy
`captions-wasm/tests/cases/mod.rs` and `captions-wasm/tests/expected/` into sonisub's `tests/render/`,
adapt call sites, run sonisub's tests (an `.srt` fixture that changes is explained in the PR), and open
a PR there following sonisub's own process; link it from this release's PR. A release that changes
`captions-wasm`'s output also gets an issue or PR in frename-web moving its URL. If a repository is
outside this session's access, file an issue there instead (labelled `feature`, body `🤖 agent:`, the
version, what changed, what must be done).

## Labels

The same labels as sonisub: `P1` `P2` `P3`, `regression`, `feature`, `process`, `bug`, `needs-design`,
`approved`, `idea`, `in-progress`, `needs-owner`, `owner-review`, `hold`, `blocked`, `rejected`,
`agent`, `release-failed`; meanings as in sonisub's `CLAUDE.md` (Labels).

## Owner setup (one-time, GitHub settings)

Settings → Rules → Rulesets → new branch ruleset for `main`, enforcement Active, no bypass list:
require a pull request (0 approvals), require status checks `ci-linux`, `ci-windows` and `ci-wasm` and
branches up to date, block force pushes, restrict deletions. Settings → General → Pull Requests: allow
squash merging only. Settings → Secrets and variables → Actions: `CARGO_REGISTRY_TOKEN` (crates.io
publish of `captions`).

## Never

- Commit secrets or print them. `CARGO_REGISTRY_TOKEN` exists only in CI.
- Run `cargo publish` (other than `--dry-run`) or `cargo yank`: publishing is `release.yml`'s.
- Skip, disable or weaken a test to get CI green, or rewrite `tests/expected` or fixtures to make a
  failing test pass without explaining the diff in the PR.
- Force-push `main` or rewrite its history.
- Merge a PR whose CI is not green on its latest commit.
