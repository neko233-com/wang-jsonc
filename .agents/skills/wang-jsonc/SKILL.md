---
name: wang-jsonc
description: "Clean and parse JSONC comments/trailing commas while preserving strings."
---

<!-- wang-library-agent-skill:v1 -->
# wang-jsonc

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-jsonc`, manifest version `0.2.0`, entry `src/JsonC.wang`.
- Source revision: `6d8efe339f687520b1c9c3adaae5b2af207966ee` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency alias: WangJson (exact 773cb30ac82968053c8108b3193bffce6f522b84). Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/JsonC.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `JsonCCodec = { git = "https://github.com/neko233-com/wang-jsonc", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import JsonCCodec;`. Do not silently update an existing lock.

## Choose the API

Bounded JSONC preprocessing only: // line comments (CR/LF) and /* */ block comments outside strings, one trailing comma after a valid nonempty member/element. Replaces admitted bytes with spaces, preserving source UTF-8 byte offsets and line endings; does not splice tokens. Unterminated comments/strings, empty/duplicate commas and invalid JSON refuse. `CleanLimited(text,maxBytes)->Cleaned` returns Ok/Text/Error/At (source byte offset for preprocessing errors, -1 limits); default Clean/StripComments/StripTrailingCommas convenience returns empty on refusal or valid empty. StripTrailingCommas expects already comment-free text. `ParseLimited` delegates strict integer-only WangJson, including exact Unicode controls/int64, duplicate decoded keys, malformed grammar and limits. Default 1MiB, explicit ceiling 8MiB, depth64, default65536 tokens/max262144, ≤4096 keys/object. Stringify/StringifyLimited delegate exact checked WangJson writer. No float/exponent, full JSON5 or config execution.

## Boundaries

- Inspect result Ok/Error; never use partial values on refusal.

## Local validation

- Start with `CWANG=0 wang check .`; run only the affected existing test group(s): `tests/JsonC.test.wang`.
- Example from repo root: `CWANG=0 wang test tests/JsonC.test.wang --strict -j 1` and `CWANG=0 wang test tests/JsonC.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

Current version0.2 source SHA256 9ac3afc32d21a442c1df9d7127654ebbc5409afe9a7398c1b67e7974bf356de3, exact strict19f2689062bb47d7bda30414ebe1b4c352696c47faf16c166d863b6e27d1cc55 root/test and 4/4 primary VM. Prior source revision historical.
