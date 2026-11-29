---
name: review-gate
description: >
  Independent multi-agent review that decides whether a capt-rust change (code PR or design doc)
  may merge. Use before opening or merging any agent-made PR, after every fix round, and when
  asked to "review", "gate" or "check if this is ready for main".
---

# Review gate

The author of a change never judges it. Reviewers are subagents started with fresh context: they get
the issue, the design doc (if any), the commit SHA under review, the PR body (for the sample
output), and the diff against `main` — not the author's reasoning. Run them in parallel. A verdict
applies to that SHA only.

## Reviewers

Code PR — all three, every round:

1. **Correctness** — tries to break the change. Reads the diff and the code around it, looks for
   logic errors, panics/`unwrap` in production paths, and in particular:
   - input from outside: a CAPT file or words JSON from a user or a browser is untrusted —
     huge or negative times, huge speaker numbers, empty words, broken UTF-8 or headers must give
     an error or a sane result, never a panic, an overflow or a huge allocation (in WebAssembly a
     panic kills the page's module);
   - output: timing and numbering, cue cutting (sentence ends, punctuation, pauses, never mixing
     speakers, line limits), each format against its specification (SRT, WebVTT, ASS, TTML/IMSC,
     SBV, LRC, YTT, Adobe's transcript format, Fairlight's cue list), non-ASCII text;
   - `captions-wasm` gives byte for byte what `captions` makes (`tests/expected`), its options
     and their defaults match `captions`, its TypeScript types match what it returns;
   - regressions in callers: sonisub (Rust, from crates.io) and frename-web (`captions-wasm`).
   Runs the local gate (`nightly` step 5). Where it suspects a bug it writes a failing test to
   prove it. Checks
   `git diff origin/main... -- '*.rs' '*.toml' 'rust-toolchain*' '.cargo/**' '.github/**' 'tests/fixtures/**' 'captions-wasm/tests/**'`
   for weakened gates: removed or loosened asserts, new `#[ignore]`, deleted tests, `cfg` that
   hides a test on the CI platforms, expected files or fixtures changed without a reason given in the PR, CI steps or flags removed or
   relaxed. Each is a blocker unless the issue requires it. Any change to a guarded file (list in
   `nightly` → Trust) that the issue does not explicitly ask for is a blocker.
2. **Design and quality** — could this be simpler, smaller, more in line with the codebase? Checks
   module boundaries (cue cutting in `cues`, one module per format, the CAPT format in `capt`,
   JavaScript glue only in `captions-wasm`), naming, duplication, dead code, new dependencies
   (needed? default features off? do they build for `wasm32-unknown-unknown`? how much do they add
   to the `.wasm` size?), scope creep
   beyond the issue, missing tests for new behaviour, doc comments on new public items.
3. **Product** — does it do what the issue and design ask, from the user's point of view?
   - Output files: subtitles a video editor, a player or a platform (YouTube, Premiere,
     Resolve) would accept without fixing; the CAPT format stays readable and editable by hand,
     and a file that parsed before still parses (a changed meaning is a breaking change).
   - Library API (Rust and `captions-wasm`): easy to call right and hard to call wrong,
     consistent with the existing writers and `Layout`, option names the same in Rust and
     JavaScript, error messages that say what is wrong and where (line numbers for CAPT), no
     needless breaking change; a breaking change is named in `version.md` with what callers must
     change, and the PR says what sonisub and frename-web must change.
   - READMEs, `docs/capt.md` and `version.md` text (short, per `readme` skill; the examples match
     the code).
   - The PR body has `## Sample output` with the files or calls for every visible
     change, or "No visible change." when there is none (a missing or wrong sample is a `major`
     finding).

Design doc (advisory only, one round, never blocks; see `nightly` step 3) — reviewers 2 and 3,
judging the design: missing flows, edge cases, cost, simpler alternatives, feasibility (is every
API/format/price claim sourced?).

## Verdict format

Each reviewer returns:

```
VERDICT: APPROVE | CHANGES_REQUIRED
FINDINGS:
- [blocker|major|minor] file:line — problem — concrete failure scenario — suggested fix
```

APPROVE is allowed with only `minor` findings. Any `blocker` or `major` means CHANGES_REQUIRED.
A finding without a concrete failure scenario or a concrete improvement is dropped.

## Loop

1. Fix every blocker/major (and minors that are cheap and clearly right).
2. Re-run the local gate.
3. Start a **new** round with fresh reviewers (never reuse a reviewer that saw an earlier round —
   it anchors on its old findings). Give them the full current diff.
4. Repeat until all three approve in the same round. Four rounds without that → the change is
   finished as far as possible and left unmerged for the owner (`nightly` → "Owner review").

Record every round in the PR description: SHA, each reviewer's verdict, findings count, what was fixed.
