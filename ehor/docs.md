# juzaz

I wrote juzaz after the third time shrinkwrap rubric in version strings broke a release; it is one TypeScript file.

juzaz - shrinkwrap rubric for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/v/releases) and [wiki](https://github.com/tahuq/v/wiki)

## Motivation

It is easy to assume this is solved. It is not: build metadata after + is ignored for precedence, while numeric pre-release identifiers compare numerically, others lexically.

## Getting it

```sh
npm install github:tahuq/v
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx juzaz sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- Leading zeros in numeric fields are invalid.
- Pre-release versions sort before the release with the same core version.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Build metadata after + is ignored for precedence. Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
juzaz [repair] version #1: build metadata after + is ignored for precedence
juzaz [repair] version #2: numeric pre-release identifiers compare numerically, others 
juzaz [repair] version #3: caret ranges treat 0.x versions differently from 1.x and abo
juzaz [repair] version #4: leading zeros in numeric fields are invalid
juzaz [repair] version #5: pre-release versions sort before the release with the same c
juzaz [note] version #6: a leading v is common in tags but not part of the semver gra
juzaz [pass] version #7: build metadata after + is ignored for precedence
juzaz [repair] version #8: numeric pre-release identifiers compare numerically, others 
juzaz [note] version #9: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
