# xeruz

I wrote xeruz after the third time pct triage in email addresses and headers broke a release; it is one Python file.

xeruz - pct triage for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/pom/releases) and [wiki](https://github.com/fehoz/pom/wiki)

## Motivation

Background. A valid syntax says nothing about whether the mailbox exists. On top of that, header lines must be folded under 998 characters.

## Running it

```sh
python -m xeruz sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Internationalized addresses need SMTPUTF8 support end to end.
- Plus addressing (user+tag) is supported by many providers but not all.
- Display names with commas must be quoted.
- The local part is case-sensitive by spec but almost never in practice.

## Getting it

```sh
pip install git+https://github.com/fehoz/pom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N addresss |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters. Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all. Display names with commas must be quoted. The local part is case-sensitive by spec but almost never in practice.

## Sample output

```
xeruz [note] address #1: a valid syntax says nothing about whether the mailbox exists
xeruz [note] address #2: header lines must be folded under 998 characters
xeruz [pass] address #3: internationalized addresses need SMTPUTF8 support end to end
xeruz [note] address #4: plus addressing (user+tag) is supported by many providers bu
xeruz [note] address #5: display names with commas must be quoted
xeruz [pass] address #6: the local part is case-sensitive by spec but almost never in
xeruz [pass] address #7: a valid syntax says nothing about whether the mailbox exists
xeruz [note] address #8: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

xeruz only handles pct triage for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
