# fecox

fecox checks color values for indexed recap problems and prints a short, stable report you can diff in CI.

fecox - indexed recap for color values, in Python


## Links

- [Releases](https://github.com/fehoz/pom/releases) and [wiki](https://github.com/fehoz/pom/wiki)

## Motivation

Background. HSL lightness is not perceptually uniform; OKLCH is closer. On top of that, WCAG contrast uses relative luminance, not perceived lightness.

## Getting it

```sh
pip install git+https://github.com/fehoz/pom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m fecox sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N colors |

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- Hex colors come in 3, 4, 6 and 8 digit forms.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness. Alpha may be written as 0-1 or as a percentage. SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling.

## Sample output

```
fecox [note] color #1: HSL lightness is not perceptually uniform; OKLCH is closer
fecox [pass] color #2: WCAG contrast uses relative luminance, not perceived lightne
fecox [repair] color #3: alpha may be written as 0-1 or as a percentage
fecox [note] color #4: sRGB values are gamma-encoded, so averaging them darkens the
fecox [note] color #5: hex colors come in 3, 4, 6 and 8 digit forms
fecox [note] color #6: named CSS colors differ slightly from X11 names with the sam
fecox [note] color #7: HSL lightness is not perceptually uniform; OKLCH is closer
fecox [repair] color #8: WCAG contrast uses relative luminance, not perceived lightne
fecox [note] color #9: alpha may be written as 0-1 or as a percentage
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
