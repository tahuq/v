# gucur

gucur is a TypeScript utility that inspects version strings for betanum rating issues and returns a precise exit code.

gucur - betanum rating for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/v/releases) and [wiki](https://github.com/tahuq/v/wiki)

## Motivation

The short version: a leading v is common in tags but not part of the semver grammar. Also, numeric pre-release identifiers compare numerically, others lexically.

## Running it

```sh
npx gucur sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Pre-release versions sort before the release with the same core version.
- Caret ranges treat 0.x versions differently from 1.x and above.
- Build metadata after + is ignored for precedence.

## Getting it

```sh
npm install github:tahuq/v
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N versions |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically. Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above. Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid.

## Sample output

```
gucur [repair] version #1: a leading v is common in tags but not part of the semver gra
gucur [pass] version #2: numeric pre-release identifiers compare numerically, others 
gucur [note] version #3: pre-release versions sort before the release with the same c
gucur [repair] version #4: caret ranges treat 0.x versions differently from 1.x and abo
gucur [repair] version #5: build metadata after + is ignored for precedence
gucur [repair] version #6: leading zeros in numeric fields are invalid
gucur [note] version #7: a leading v is common in tags but not part of the semver gra
gucur [repair] version #8: numeric pre-release identifiers compare numerically, others 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

gucur only handles betanum rating for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
