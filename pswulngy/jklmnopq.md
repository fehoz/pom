# luveg

luveg exists because uri breakdown on DNS records kept going wrong in our scripts.

luveg - uri breakdown for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/pom/releases) and [wiki](https://github.com/fehoz/pom/wiki)

## Motivation

The short version: SPF allows at most 10 DNS lookups during evaluation. Also, a CNAME cannot coexist with other records at the same name.

## Getting it

```sh
npm install github:fehoz/pom
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx luveg sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## What it catches

- Wildcard records do not match names that exist with other types.
- TXT records longer than 255 bytes are split into several strings.
- Trailing dots make a name absolute; without one it may be completed with a search domain.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

SPF allows at most 10 DNS lookups during evaluation. A CNAME cannot coexist with other records at the same name. Wildcard records do not match names that exist with other types. TXT records longer than 255 bytes are split into several strings. Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Sample output

```
luveg [repair] record #1: SPF allows at most 10 DNS lookups during evaluation
luveg [note] record #2: a CNAME cannot coexist with other records at the same name
luveg [pass] record #3: wildcard records do not match names that exist with other ty
luveg [pass] record #4: TXT records longer than 255 bytes are split into several str
luveg [pass] record #5: trailing dots make a name absolute; without one it may be co
luveg [pass] record #6: TTLs are cached by resolvers, so lowering one takes effect o
luveg [pass] record #7: SPF allows at most 10 DNS lookups during evaluation
luveg [note] record #8: a CNAME cannot coexist with other records at the same name
luveg [repair] record #9: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
