# wocew

wocew is a Python utility that inspects TOML files for binint baseline issues and returns a precise exit code.

wocew - binint baseline for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/pom/releases) and [wiki](https://github.com/fehoz/pom/wiki)

## Motivation

Background. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. On top of that, inline tables cannot span multiple lines in TOML 1.0.

## Running it

```sh
python -m wocew sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A table cannot be defined twice, even with the same keys.
- Integers are 64-bit, so larger values must be strings.
- Dotted keys and table headers can define the same table in conflicting ways.
- Local date-times carry no offset and are easy to misread as UTC.

## Getting it

```sh
pip install git+https://github.com/fehoz/pom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N tables |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Inline tables cannot span multiple lines in TOML 1.0. A table cannot be defined twice, even with the same keys. Integers are 64-bit, so larger values must be strings. Dotted keys and table headers can define the same table in conflicting ways. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
wocew [note] table #1: arrays of tables ([[x]]) and plain arrays look similar but b
wocew [pass] table #2: inline tables cannot span multiple lines in TOML 1.0
wocew [pass] table #3: a table cannot be defined twice, even with the same keys
wocew [note] table #4: integers are 64-bit, so larger values must be strings
wocew [pass] table #5: dotted keys and table headers can define the same table in c
wocew [note] table #6: local date-times carry no offset and are easy to misread as 
wocew [note] table #7: arrays of tables ([[x]]) and plain arrays look similar but b
wocew [note] table #8: inline tables cannot span multiple lines in TOML 1.0
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

wocew only handles binint baseline for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
