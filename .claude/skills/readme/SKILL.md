---
name: readme
description: >
  How to write and update capt-rust's READMEs (README.md, captions/README.md,
  captions-wasm/README.md, docs/capt.md) and version.md entries. Use whenever a change is visible
  to a caller (library API, the files the writers make, captions-wasm's functions and options, the
  CAPT format), when editing a README, or when reviewing user-facing text.
---

# READMEs for users

Readers are developers who call the code: Rust callers read `captions/README.md` (also the crate's
page on crates.io), web and Node callers read `captions-wasm/README.md`, and anyone writing or
editing CAPT files reads `docs/capt.md`. The root `README.md` only says what the repository is and
points to those.

## Rules

- Plain language, short sentences, second person.
- Show what it does first: a short code sample that runs, then the details a caller needs.
- Name only public items; the dependency line and the install URL match the current version.
- A new function, option or format gets a line where a reader would look for it; the full list is
  the doc comments (`cargo doc`) and `formats()`, not the README.
- A change to the CAPT format updates `docs/capt.md` in the same PR.
- Keep it compact: when adding, check whether an older paragraph can be shortened or removed.
- English only.

## version.md

Follow `.claude/skills/create-release-version/SKILL.md`. One line per visible change, written as
what a caller can now do or what now behaves differently. A breaking API change says what callers
must change.
