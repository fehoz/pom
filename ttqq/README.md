# halug

I wrote halug after the third time binint measure in TOML files broke a release; it is one Python file.

halug - binint measure for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/pom/releases) and [wiki](https://github.com/fehoz/pom/wiki)

## Motivation

The short version: local date-times carry no offset and are easy to misread as UTC. Also, integers are 64-bit, so larger values must be strings.

## Running it

```sh
python -m halug sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dotted keys and table headers can define the same table in conflicting ways.
- Inline tables cannot span multiple lines in TOML 1.0.
- A table cannot be defined twice, even with the same keys.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Getting it

```sh
pip install git+https://github.com/fehoz/pom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N tables |

## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Local date-times carry no offset and are easy to misread as UTC. Integers are 64-bit, so larger values must be strings. Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0. A table cannot be defined twice, even with the same keys. Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Sample output

```
halug [pass] table #1: local date-times carry no offset and are easy to misread as 
halug [pass] table #2: integers are 64-bit, so larger values must be strings
halug [repair] table #3: dotted keys and table headers can define the same table in c
halug [note] table #4: inline tables cannot span multiple lines in TOML 1.0
halug [pass] table #5: a table cannot be defined twice, even with the same keys
halug [pass] table #6: arrays of tables ([[x]]) and plain arrays look similar but b
halug [note] table #7: local date-times carry no offset and are easy to misread as 
halug [note] table #8: integers are 64-bit, so larger values must be strings
halug [note] table #9: dotted keys and table headers can define the same table in c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

halug only handles binint measure for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
