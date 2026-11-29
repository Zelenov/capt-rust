# capt-rust

Subtitles and transcripts from words with timing, and the CAPT transcript format, in Rust and in the
browser. No network, no speech provider: give it words (or a CAPT file), it lays them out.

What it makes: SRT, WebVTT, ASS (a style per speaker, karaoke), TTML / IMSC, YouTube's SBV and YTT, LRC,
Premiere Pro transcripts, DaVinci Resolve Fairlight ADR cue lists and plain text transcripts.

| Package | For | Get it |
|---|---|---|
| [`captions`](captions/README.md) | Rust | `captions = "0.3"` from [crates.io](https://crates.io/crates/captions) |
| [`captions-wasm`](captions-wasm/README.md) | web pages and Node (WebAssembly, an ES module with TypeScript types) | `npm i https://github.com/Zelenov/capt-rust/releases/download/v0.3.1/captions-wasm-0.3.1.tgz` |

CAPT, the transcript as small text you can read and edit: [docs/capt.md](docs/capt.md).

[sonisub](https://github.com/Zelenov/sonisub) uses it to turn Soniox speech-to-text into subtitles;
`captions-wasm` gives byte for byte what `sonisub render` writes.

## Build and test

```sh
cargo test                                  # captions
cd captions-wasm && wasm-pack test --node   # captions-wasm under Node (BLESS=1 rewrites tests/expected)
cd captions-wasm && wasm-pack build --release --target web   # the npm package in captions-wasm/pkg
```

`captions-wasm` needs [wasm-pack](https://github.com/drager/wasm-pack) and the `wasm32-unknown-unknown` target.

## Releases

A change to `version.md` on `main` makes release `vX.Y.Z` (the `captions` version) with
`captions-wasm-X.Y.Z.tgz`, then publishes `captions` to crates.io.

## License

MIT, see [LICENSE](LICENSE).
