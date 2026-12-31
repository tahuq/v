# xobut

xobut is a TypeScript utility that inspects YAML documents for mapping ranking issues and returns a precise exit code.

xobut - mapping ranking for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/tahuq/v/releases) and [wiki](https://github.com/tahuq/v/wiki)

## Getting it

```sh
npm install github:tahuq/v
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx xobut sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N documents |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: anchors and aliases can expand exponentially (the billion laughs pattern). Also, a document can hold several streams separated by ---.

## What it catches

- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Tabs are not allowed for indentation, only spaces.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

Anchors and aliases can expand exponentially (the billion laughs pattern). A document can hold several streams separated by ---. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Tabs are not allowed for indentation, only spaces.

## Sample output

```
xobut [repair] document #1: anchors and aliases can expand exponentially (the billion la
xobut [note] document #2: a document can hold several streams separated by ---
xobut [pass] document #3: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
xobut [note] document #4: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
xobut [repair] document #5: the Norway problem: unquoted NO, off and y become booleans u
xobut [pass] document #6: tabs are not allowed for indentation, only spaces
xobut [note] document #7: anchors and aliases can expand exponentially (the billion la
xobut [pass] document #8: a document can hold several streams separated by ---
xobut [repair] document #9: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
