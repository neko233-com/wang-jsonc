---
name: wang-jsonc
description: "Clean and parse JSONC comments/trailing commas while preserving strings."
---

<!-- wang-library-agent-skill:v1 -->
# wang-jsonc

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-jsonc`, manifest version `0.1.0`, entry `src/lib.wang`.
- Source revision: `6d8efe339f687520b1c9c3adaae5b2af207966ee` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency aliases: wjson. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `jsonc = { git = "https://github.com/neko233-com/wang-jsonc", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import jsonc;`. Do not silently update an existing lock.

## Choose the API

`StripComments`, `StripTrailingCommas`, `Clean`, `Parse`, `Stringify`

- Use Clean/Parse while preserving quoted escapes and URLs; check parser result and exact pinned JSON dependency.

## Boundaries

- JSONC subset, not JS or arbitrary config evaluation; legacy wang-json dependency may require canonical migration.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/JsonC.test.wang`.
- Example from repo root: `wang test tests/JsonC.test.wang --strict -j 1` and `wang test tests/JsonC.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
