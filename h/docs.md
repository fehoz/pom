# fezil

I wrote fezil after the third time fractional checkup in TOML files broke a release; it is one Python file.

fezil - fractional checkup for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/pom/releases) and [wiki](https://github.com/fehoz/pom/wiki)

## Motivation

Background. Integers are 64-bit, so larger values must be strings. On top of that, a table cannot be defined twice, even with the same keys.

## Running it

```sh
python -m fezil sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Dotted keys and table headers can define the same table in conflicting ways.
- Inline tables cannot span multiple lines in TOML 1.0.

## Getting it

```sh
pip install git+https://github.com/fehoz/pom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N tables |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Integers are 64-bit, so larger values must be strings. A table cannot be defined twice, even with the same keys. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
fezil [pass] table #1: integers are 64-bit, so larger values must be strings
fezil [note] table #2: a table cannot be defined twice, even with the same keys
fezil [note] table #3: arrays of tables ([[x]]) and plain arrays look similar but b
fezil [pass] table #4: dotted keys and table headers can define the same table in c
fezil [note] table #5: inline tables cannot span multiple lines in TOML 1.0
fezil [note] table #6: local date-times carry no offset and are easy to misread as 
fezil [note] table #7: integers are 64-bit, so larger values must be strings
fezil [repair] table #8: a table cannot be defined twice, even with the same keys
fezil [note] table #9: arrays of tables ([[x]]) and plain arrays look similar but b
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

fezil only handles fractional checkup for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
