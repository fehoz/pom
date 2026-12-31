# rupor

I wrote rupor after the third time hsv outline in color values broke a release; it is one Python file.

rupor - hsv outline for color values, in Python


## Links

- [Releases](https://github.com/fehoz/pom/releases) and [wiki](https://github.com/fehoz/pom/wiki)

## Motivation

The short version: sRGB values are gamma-encoded, so averaging them darkens the result. Also, hex colors come in 3, 4, 6 and 8 digit forms.

## Running it

```sh
python -m rupor sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- HSL lightness is not perceptually uniform; OKLCH is closer.
- WCAG contrast uses relative luminance, not perceived lightness.
- Alpha may be written as 0-1 or as a percentage.
- Named CSS colors differ slightly from X11 names with the same spelling.

## Getting it

```sh
pip install git+https://github.com/fehoz/pom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N colors |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms. HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness. Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling.

## Sample output

```
rupor [repair] color #1: sRGB values are gamma-encoded, so averaging them darkens the
rupor [repair] color #2: hex colors come in 3, 4, 6 and 8 digit forms
rupor [note] color #3: HSL lightness is not perceptually uniform; OKLCH is closer
rupor [note] color #4: WCAG contrast uses relative luminance, not perceived lightne
rupor [pass] color #5: alpha may be written as 0-1 or as a percentage
rupor [note] color #6: named CSS colors differ slightly from X11 names with the sam
rupor [pass] color #7: sRGB values are gamma-encoded, so averaging them darkens the
rupor [pass] color #8: hex colors come in 3, 4, 6 and 8 digit forms
rupor [pass] color #9: HSL lightness is not perceptually uniform; OKLCH is closer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

rupor only handles hsv outline for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
