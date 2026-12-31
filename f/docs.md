# buveg

buveg is a Python utility that inspects URLs for referrer glance issues and returns a precise exit code.

buveg - referrer glance for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/pom/releases) and [wiki](https://github.com/fehoz/pom/wiki)

## Motivation

The short version: percent-encoding is case-insensitive in hex digits but many tools compare bytes. Also, query parameter order is not significant to most servers but breaks naive caching.

## Getting it

```sh
pip install git+https://github.com/fehoz/pom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m buveg sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N URLs |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Default ports (80, 443) are usually dropped in canonical form.
- Internationalized domain names are compared in punycode form.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Query parameter order is not significant to most servers but breaks naive caching. The WHATWG URL standard and RFC 3986 parse some inputs differently. Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form. A path of /a/../b normalizes to /b, which some proxies skip.

## Sample output

```
buveg [repair] URL #1: percent-encoding is case-insensitive in hex digits but many 
buveg [note] URL #2: query parameter order is not significant to most servers but
buveg [repair] URL #3: the WHATWG URL standard and RFC 3986 parse some inputs diffe
buveg [repair] URL #4: default ports (80, 443) are usually dropped in canonical for
buveg [repair] URL #5: internationalized domain names are compared in punycode form
buveg [pass] URL #6: a path of /a/../b normalizes to /b, which some proxies skip
buveg [repair] URL #7: percent-encoding is case-insensitive in hex digits but many 
buveg [note] URL #8: query parameter order is not significant to most servers but
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
