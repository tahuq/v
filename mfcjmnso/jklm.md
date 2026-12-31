# jodek

I wrote jodek after the third time syslog leak in Dockerfiles broke a release; it is one Python file.

jodek - syslog leak for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/v/releases) and [wiki](https://github.com/tahuq/v/wiki)

## Motivation

The short version: shell-form CMD runs under /bin/sh -c and does not receive signals directly. Also, each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Running it

```sh
python -m jodek sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A .dockerignore file controls what reaches the build context.
- The latest tag is mutable and breaks reproducible builds.
- ADD auto-extracts local tar archives while COPY does not.
- Build arguments declared before FROM are only visible to FROM lines.

## Getting it

```sh
pip install git+https://github.com/tahuq/v
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context. The latest tag is mutable and breaks reproducible builds. ADD auto-extracts local tar archives while COPY does not. Build arguments declared before FROM are only visible to FROM lines.

## Sample output

```
jodek [repair] instruction #1: shell-form CMD runs under /bin/sh -c and does not receive si
jodek [pass] instruction #2: each RUN line creates a layer, so cleanup in a later line do
jodek [note] instruction #3: a .dockerignore file controls what reaches the build context
jodek [note] instruction #4: the latest tag is mutable and breaks reproducible builds
jodek [pass] instruction #5: ADD auto-extracts local tar archives while COPY does not
jodek [pass] instruction #6: build arguments declared before FROM are only visible to FRO
jodek [pass] instruction #7: shell-form CMD runs under /bin/sh -c and does not receive si
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

jodek only handles syslog leak for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
