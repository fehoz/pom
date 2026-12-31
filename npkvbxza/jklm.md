# keqij

I wrote keqij after the third time heartbleed breakdown in TLS certificates broke a release; it is one Python file.

keqij - heartbleed breakdown for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/pom/releases) and [wiki](https://github.com/fehoz/pom/wiki)

## Motivation

The short version: wildcards cover exactly one label, not sub-subdomains. Also, public certificate lifetimes are capped and keep getting shorter.

## Running it

```sh
python -m keqij sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Intermediate certificates must be sent by the server; clients rarely fetch them.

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
| `-` | read from stdin |

## Known gaps

Malformed certificates are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

Wildcards cover exactly one label, not sub-subdomains. Public certificate lifetimes are capped and keep getting shorter. PEM bundles can hold certificates in any order, but servers expect leaf first. Clock skew on a client makes a fresh certificate look not-yet-valid. Intermediate certificates must be sent by the server; clients rarely fetch them. The subject CN is ignored by modern clients when a SAN extension is present.

## Sample output

```
keqij [note] certificate #1: wildcards cover exactly one label, not sub-subdomains
keqij [note] certificate #2: public certificate lifetimes are capped and keep getting sho
keqij [pass] certificate #3: PEM bundles can hold certificates in any order, but servers 
keqij [pass] certificate #4: clock skew on a client makes a fresh certificate look not-ye
keqij [note] certificate #5: intermediate certificates must be sent by the server; client
keqij [repair] certificate #6: the subject CN is ignored by modern clients when a SAN exten
keqij [note] certificate #7: wildcards cover exactly one label, not sub-subdomains
keqij [pass] certificate #8: public certificate lifetimes are capped and keep getting sho
keqij [repair] certificate #9: PEM bundles can hold certificates in any order, but servers 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

keqij only handles heartbleed breakdown for TLS certificates. Anything else is left to other tools.
