# jadil

jadil exists because ixfr baseline on DNS records kept going wrong in our scripts.

jadil - ixfr baseline for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/v/releases) and [wiki](https://github.com/tahuq/v/wiki)

## Motivation

Background. A CNAME cannot coexist with other records at the same name. On top of that, SPF allows at most 10 DNS lookups during evaluation.

## Running it

```sh
npx jadil sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcard records do not match names that exist with other types.
- TXT records longer than 255 bytes are split into several strings.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Getting it

```sh
npm install github:tahuq/v
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N records |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types. TXT records longer than 255 bytes are split into several strings. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain.

## Sample output

```
jadil [repair] record #1: a CNAME cannot coexist with other records at the same name
jadil [repair] record #2: SPF allows at most 10 DNS lookups during evaluation
jadil [pass] record #3: wildcard records do not match names that exist with other ty
jadil [pass] record #4: TXT records longer than 255 bytes are split into several str
jadil [pass] record #5: TTLs are cached by resolvers, so lowering one takes effect o
jadil [note] record #6: trailing dots make a name absolute; without one it may be co
jadil [repair] record #7: a CNAME cannot coexist with other records at the same name
jadil [note] record #8: SPF allows at most 10 DNS lookups during evaluation
jadil [note] record #9: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

jadil only handles ixfr baseline for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
