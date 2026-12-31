# liwin

liwin is a Python utility that inspects email addresses and headers for tlsrpt checkup issues and returns a precise exit code.

liwin - tlsrpt checkup for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/pom/releases) and [wiki](https://github.com/fehoz/pom/wiki)

## Motivation

Background. The local part is case-sensitive by spec but almost never in practice. On top of that, a valid syntax says nothing about whether the mailbox exists.

## Getting it

```sh
pip install git+https://github.com/fehoz/pom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m liwin sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N addresss |

## What it catches

- Internationalized addresses need SMTPUTF8 support end to end.
- Plus addressing (user+tag) is supported by many providers but not all.
- Header lines must be folded under 998 characters.
- Display names with commas must be quoted.

## Questions

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all. Header lines must be folded under 998 characters. Display names with commas must be quoted.

## Sample output

```
liwin [note] address #1: the local part is case-sensitive by spec but almost never in
liwin [repair] address #2: a valid syntax says nothing about whether the mailbox exists
liwin [pass] address #3: internationalized addresses need SMTPUTF8 support end to end
liwin [pass] address #4: plus addressing (user+tag) is supported by many providers bu
liwin [pass] address #5: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
