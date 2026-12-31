# bebaf

bebaf checks DNS records for keytag leak problems and prints a short, stable report you can diff in CI.

bebaf - keytag leak for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/v/releases) and [wiki](https://github.com/tahuq/v/wiki)

## Motivation

Background. SPF allows at most 10 DNS lookups during evaluation. On top of that, trailing dots make a name absolute; without one it may be completed with a search domain.

## Running it

```sh
npx bebaf sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- Wildcard records do not match names that exist with other types.
- TXT records longer than 255 bytes are split into several strings.

## Getting it

```sh
npm install github:tahuq/v
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N records |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed records are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

SPF allows at most 10 DNS lookups during evaluation. Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Wildcard records do not match names that exist with other types. TXT records longer than 255 bytes are split into several strings. A CNAME cannot coexist with other records at the same name.

## Sample output

```
bebaf [pass] record #1: SPF allows at most 10 DNS lookups during evaluation
bebaf [pass] record #2: trailing dots make a name absolute; without one it may be co
bebaf [pass] record #3: TTLs are cached by resolvers, so lowering one takes effect o
bebaf [note] record #4: wildcard records do not match names that exist with other ty
bebaf [pass] record #5: TXT records longer than 255 bytes are split into several str
bebaf [note] record #6: a CNAME cannot coexist with other records at the same name
bebaf [pass] record #7: SPF allows at most 10 DNS lookups during evaluation
bebaf [note] record #8: trailing dots make a name absolute; without one it may be co
bebaf [repair] record #9: TTLs are cached by resolvers, so lowering one takes effect o
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

bebaf only handles keytag leak for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
