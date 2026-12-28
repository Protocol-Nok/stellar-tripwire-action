# stellar-tripwire-action

[![test](https://github.com/Protocol-Nok/stellar-tripwire-action/actions/workflows/test.yml/badge.svg)](https://github.com/Protocol-Nok/stellar-tripwire-action/actions/workflows/test.yml)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

**Run the [stellar-tripwire](https://github.com/Protocol-Nok/stellar-tripwire) ledger conformance corpus against your SDK adapter, your indexer adapter, or both, in CI.**

Downloads the `tripwire` binary and the published
[corpus](https://github.com/Protocol-Nok/stellar-tripwire-corpus), runs your
adapter(s) against it, and fails the job if anything disagrees with the network.

## Usage

Write an adapter for your SDK first — see
[stellar-tripwire's adapter protocol](https://github.com/Protocol-Nok/stellar-tripwire/blob/main/docs/adapter-protocol.md).
The [JS adapter](https://github.com/Protocol-Nok/stellar-tripwire/tree/main/adapters/js)
is a working example.

```yaml
- uses: actions/checkout@v4
- uses: Protocol-Nok/stellar-tripwire-action@v1
  with:
    adapter: "node ./my-adapter.mjs"
```

If you're testing an *indexer* rather than (or in addition to) an SDK, write an
indexer adapter against [the replay protocol](https://github.com/Protocol-Nok/stellar-tripwire/blob/main/docs/replay-protocol.md)
instead — the [reference JS indexers](https://github.com/Protocol-Nok/stellar-tripwire/tree/main/replay/reference-js)
are working examples, one correct and one deliberately broken — and pass it as
`replay-adapter`:

```yaml
- uses: actions/checkout@v4
- uses: Protocol-Nok/stellar-tripwire-action@v1
  with:
    replay-adapter: "node ./my-indexer.mjs"
```

Both inputs can be set at once to run both checks in the same step; at least
one of the two is required.

## Inputs

| Input | Default | Meaning |
|---|---|---|
| `adapter` | *(unset)* | Command that runs your SDK adapter against the root corpus. The corpus directory is appended as its last argument. |
| `replay-adapter` | *(unset)* | Command that runs your indexer adapter against the replay corpus. The replay corpus directory is appended as its last argument. |
| `tripwire-version` | `v0.2.0` | Release tag of `stellar-tripwire` to run. |
| `corpus-ref` | `main` | Git ref of `stellar-tripwire-corpus` to test against. |
| `fail-on-unsupported` | `false` | Also fail the job if any SDK check comes back `unsupported`. Doesn't apply to the replay side, which has no equivalent status. |

At least one of `adapter` or `replay-adapter` must be set; the action fails
fast with a clear error if neither is.

### Path separators

`adapter` runs through Git Bash even on Windows, and this action inserts it
*unquoted* into that shell's command line on purpose, so e.g. `"node ./x.mjs"`
becomes two separate arguments rather than one. Bash strips backslashes from
unquoted text, treating them as escapes — so a Windows-style path (anything
built from `github.workspace` on a Windows runner, for example) gets corrupted.
**Use forward slashes and relative paths in `adapter`**, e.g. `node
ref-adapter/adapter.mjs`, which work on all three platforms; this is also what
`.github/workflows/test.yml` does.

## Outputs

`pass`, `fail`, `unsupported` — the SDK-side counts, empty if `adapter` wasn't set.

`replay-pass`, `replay-dropped`, `replay-missing` — the replay-side counts,
empty if `replay-adapter` wasn't set. `dropped` is an observation the indexer
processed the ledger for but didn't report; `missing` is a ledger it reported
nothing for at all. See [the replay protocol](https://github.com/Protocol-Nok/stellar-tripwire/blob/main/docs/replay-protocol.md)
for the distinction.

## How this is tested

`.github/workflows/test.yml` runs this action on Linux, macOS and Windows against
the real JS adapter cloned from `stellar-tripwire`, not a stub, and requires zero
failures against the current `@stellar/stellar-sdk`. A second job points it at a
pre-fix SDK release and requires the action to report exactly the three known
failures, proving it can actually catch something, not just pass by default.

The replay side gets the same two-sided proof: one job runs the real,
correct reference indexer and requires zero drops or misses; another runs the
real, deliberately broken reference indexer (which reproduces four bugs at
once -- wallet-backend#716, wallet-backend#731, wallet-backend#677, and the
pre-CAP-0067 assumption that only Soroban transactions emit events) and
requires exactly the four known drops.

## Versioning

`@v1` is a floating major tag: it moves to point at the latest `v1.x.y` as
those are cut, the same convention `actions/checkout` and most other GitHub
Actions use. Pin an exact tag (e.g. `@v1.0.0`) instead if you need a specific
release to never move under you. `tripwire-version` and `corpus-ref` are
independent of this action's own version and of each other -- see the Inputs
table above for their own defaults, and issue #6 for the compatibility
tradeoffs of overriding either one.

## License

Apache-2.0.
