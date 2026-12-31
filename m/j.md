# qolew

qolew is a TypeScript utility that inspects DNS records for cnamechain inventory issues and returns a precise exit code.

qolew - cnamechain inventory for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/pom/releases) and [wiki](https://github.com/fehoz/pom/wiki)

## Motivation

The short version: a CNAME cannot coexist with other records at the same name. Also, SPF allows at most 10 DNS lookups during evaluation.

## Running it

```sh
npx qolew sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TXT records longer than 255 bytes are split into several strings.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Getting it

```sh
npm install github:fehoz/pom
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Malformed records are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation. Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Wildcard records do not match names that exist with other types.

## Sample output

```
qolew [pass] record #1: a CNAME cannot coexist with other records at the same name
qolew [pass] record #2: SPF allows at most 10 DNS lookups during evaluation
qolew [pass] record #3: trailing dots make a name absolute; without one it may be co
qolew [pass] record #4: TXT records longer than 255 bytes are split into several str
qolew [repair] record #5: TTLs are cached by resolvers, so lowering one takes effect o
qolew [pass] record #6: wildcard records do not match names that exist with other ty
qolew [repair] record #7: a CNAME cannot coexist with other records at the same name
qolew [note] record #8: SPF allows at most 10 DNS lookups during evaluation
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

qolew only handles cnamechain inventory for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
