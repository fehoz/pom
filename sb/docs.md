# katur

katur checks Dockerfiles for tmpfs sanity problems and prints a short, stable report you can diff in CI.

katur - tmpfs sanity for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/pom/releases) and [wiki](https://github.com/fehoz/pom/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/pom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m katur sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N instructions |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Motivation

It is easy to assume this is solved. It is not: the latest tag is mutable and breaks reproducible builds, while shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## What it catches

- A .dockerignore file controls what reaches the build context.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- ADD auto-extracts local tar archives while COPY does not.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. A .dockerignore file controls what reaches the build context. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. ADD auto-extracts local tar archives while COPY does not. Build arguments declared before FROM are only visible to FROM lines.

## Sample output

```
katur [repair] instruction #1: the latest tag is mutable and breaks reproducible builds
katur [repair] instruction #2: shell-form CMD runs under /bin/sh -c and does not receive si
katur [pass] instruction #3: a .dockerignore file controls what reaches the build context
katur [pass] instruction #4: each RUN line creates a layer, so cleanup in a later line do
katur [note] instruction #5: ADD auto-extracts local tar archives while COPY does not
katur [pass] instruction #6: build arguments declared before FROM are only visible to FRO
katur [note] instruction #7: the latest tag is mutable and breaks reproducible builds
katur [repair] instruction #8: shell-form CMD runs under /bin/sh -c and does not receive si
katur [repair] instruction #9: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
