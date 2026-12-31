# mukob

mukob is a Python utility that inspects Dockerfiles for onbuild findings issues and returns a precise exit code.

mukob - onbuild findings for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/pom/releases) and [wiki](https://github.com/fehoz/pom/wiki)

## Motivation

Background. The latest tag is mutable and breaks reproducible builds. On top of that, a .dockerignore file controls what reaches the build context.

## Running it

```sh
python -m mukob sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- ADD auto-extracts local tar archives while COPY does not.
- Build arguments declared before FROM are only visible to FROM lines.

## Getting it

```sh
pip install git+https://github.com/fehoz/pom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N instructions |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. A .dockerignore file controls what reaches the build context. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. ADD auto-extracts local tar archives while COPY does not. Build arguments declared before FROM are only visible to FROM lines. Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Sample output

```
mukob [repair] instruction #1: the latest tag is mutable and breaks reproducible builds
mukob [note] instruction #2: a .dockerignore file controls what reaches the build context
mukob [repair] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
mukob [pass] instruction #4: ADD auto-extracts local tar archives while COPY does not
mukob [note] instruction #5: build arguments declared before FROM are only visible to FRO
mukob [note] instruction #6: each RUN line creates a layer, so cleanup in a later line do
mukob [pass] instruction #7: the latest tag is mutable and breaks reproducible builds
mukob [note] instruction #8: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

mukob only handles onbuild findings for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
