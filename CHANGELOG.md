# Changelog

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [1.0.0]

### Added
- Composite action: downloads `tripwire` and the published corpus, runs an
  adapter, reports pass/fail/unsupported counts.
- Cross-platform self-test (Linux, macOS, Windows) against the real JS adapter.
- A second self-test proving detection: fails correctly against a pre-fix SDK.

## Note

- Bumped the default `tripwire-version` to `v0.1.2`: `v0.1.1` had a real bug
  in `tripwire run`'s `--adapter`/`--json` flag parsing that this action's own
  first CI run against a real release caught (it's fixed upstream in
  stellar-tripwire's changelog). `v0.1.0` was never published at all. The
  action's interface hasn't changed.

## Note (2)

- Bumped the default `tripwire-version` to `v0.1.3`: `v0.1.2`'s Windows
  release asset had a bad `.sha256` sidecar (CRLF line ending) that this
  action's own first real Windows CI run caught. Fixed upstream; see
  stellar-tripwire's changelog.

## Note (3)

- Bumped the default `tripwire-version` to `v0.1.4`. No action-interface change
  needed: v0.1.4 only changed the corpus content (adds a captured entry), and
  this action always pulls the corpus from stellar-tripwire-corpus@main
  independently of the pinned binary version.

## Note (4)

- Bumped the default `tripwire-version` to `v0.1.5`: this is a **required**
  update, not just tracking latest. `v0.1.5` moves `tripwire run`'s adapter
  command to after a literal `--` instead of after `--adapter`; this action's
  internal invocation was updated to match. Older versions of this action
  used `v0.1.4` or earlier and would now construct an invalid command line
  against a `v0.1.5+` binary. See stellar-tripwire's changelog for why the
  CLI changed.

## Note (5)

- Added `replay-adapter`: runs `tripwire replay run` against an *indexer*
  adapter and the `replay/` corpus `stellar-tripwire-corpus` now publishes,
  reporting `replay-pass`/`replay-dropped`/`replay-missing`. `adapter` is no
  longer `required` — at least one of `adapter` or `replay-adapter` must be
  set, checked explicitly with a clear error, rather than left to fail
  confusingly later. Existing workflows that already set `adapter` are
  unaffected. Two new self-test jobs prove this the same way the SDK side
  already was: the real reference indexers from `stellar-tripwire`'s
  `replay/reference-js/`, not stubs, one correct and one deliberately
  broken.
- Bumped the default `tripwire-version` to `v0.1.6`, which first ships the
  replay harness `replay-adapter` depends on. Also required, in that sense
  — `replay-adapter` does nothing useful against an older binary that has
  no `replay` subcommand at all.
- Fixed the README's usage examples, which referenced
  `Protocol-Nok/stellar-tripwire-action@v1` — a tag that has never existed
  in this repo (no release has ever been tagged here; the self-tests only
  ever exercise `uses: ./`, a local path, so nothing had caught this).
  Pointed at `@main` instead until a real release is tagged.

## Note (7)

- Fixed Windows: the download step called `unzip` to extract the release
  zip, which stopped being on `windows-latest`'s Git Bash `PATH` at some
  point after this repo's last passing Windows run (a month earlier, same
  code, same step, clean pass -- not anything this repo changed). First
  tried `tar xf` on the theory that `tar` there is bsdtar and reads zip
  natively; it isn't -- Git Bash's own `tar` is MSYS/GNU tar there and
  rejected the zip outright ("This does not look like a tar archive"),
  caught by this v1 cut's own CI on a real `windows-latest` runner. Settled
  on PowerShell's `Expand-Archive`, which is always present on a Windows
  runner regardless of what Git Bash ships.

## Note (6)

- Bumped the default `tripwire-version` to `v0.2.0`: **required**, not just
  tracking latest, and more sharply than any earlier bump in this list.
  `stellar-tripwire-corpus@main` (this action's default `corpus-ref`) now
  publishes a `replay/manifest.json` with two observation kinds
  (`asset_transferred`, `transaction_participant`) that `v0.1.6`'s `tripwire`
  binary has no variant for at all — not a wrong result, a hard parse error.
  Verified directly: running the pinned `v0.1.6` binary against the current
  `main` replay corpus fails with `error: unknown variant
  "asset_transferred", expected "signer_added" or "trustline_created"`
  before it reports anything. `v0.2.0`'s binary parses it correctly: see
  `self-test-replay`. This is exactly the `tripwire-version`/`corpus-ref`
  mismatch issue #6 describes, just discovered the hard way instead of
  anticipated — both inputs are independently overridable, and a consumer
  who pinned `tripwire-version` without also pinning `corpus-ref` would have
  hit this the moment `stellar-tripwire-corpus@main` moved.
- `self-test-replay-detects-a-known-bug`'s expected `replay-dropped` count
  moved from `2` to `4`: `stellar-tripwire`'s `broken-indexer.mjs` picked up
  two more bugs (CAP-0067 Soroban-only event collection,
  wallet-backend#677's V0-only meta participants) against the replay
  corpus's now four entries, up from two. Verified locally against the
  real `v0.2.0` release binary and the real `main` corpus before pushing:
  good indexer `5 passed, 0 dropped, 0 missing`; broken indexer
  `1 passed, 4 dropped, 0 missing`.
