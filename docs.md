# bakog

bakog exists because naa sanity on DNS records kept going wrong in our scripts.

bakog - naa sanity for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/pom/releases) and [wiki](https://github.com/fehoz/pom/wiki)

## Motivation

The short version: SPF allows at most 10 DNS lookups during evaluation. Also, wildcard records do not match names that exist with other types.

## Getting it

```sh
npm install github:fehoz/pom
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx bakog sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## What it catches

- A CNAME cannot coexist with other records at the same name.
- TXT records longer than 255 bytes are split into several strings.
- Trailing dots make a name absolute; without one it may be completed with a search domain.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Malformed records are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types. A CNAME cannot coexist with other records at the same name. TXT records longer than 255 bytes are split into several strings. Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Sample output

```
bakog [note] record #1: SPF allows at most 10 DNS lookups during evaluation
bakog [note] record #2: wildcard records do not match names that exist with other ty
bakog [note] record #3: a CNAME cannot coexist with other records at the same name
bakog [repair] record #4: TXT records longer than 255 bytes are split into several str
bakog [note] record #5: trailing dots make a name absolute; without one it may be co
bakog [repair] record #6: TTLs are cached by resolvers, so lowering one takes effect o
bakog [pass] record #7: SPF allows at most 10 DNS lookups during evaluation
bakog [note] record #8: wildcard records do not match names that exist with other ty
bakog [repair] record #9: a CNAME cannot coexist with other records at the same name
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

bakog only handles naa sanity for DNS records. Anything else is left to other tools.
