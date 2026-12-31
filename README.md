# tulek

tulek is a TypeScript utility that inspects dates and durations for uptime measure issues and returns a precise exit code.

tulek - uptime measure for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/pom/releases) and [wiki](https://github.com/fehoz/pom/wiki)

## Motivation

It is easy to assume this is solved. It is not: ISO 8601 allows week dates and ordinal dates as well as calendar dates, while epoch timestamps can be seconds, milliseconds or microseconds.

## Running it

```sh
npx tulek sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The IANA time zone database changes several times a year.
- Adding a month to January 31 has no single right answer.
- Time zone abbreviations like CST are ambiguous across regions.

## Getting it

```sh
npm install github:fehoz/pom
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds. The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer. Time zone abbreviations like CST are ambiguous across regions. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
tulek [repair] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
tulek [pass] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
tulek [repair] timestamp #3: the IANA time zone database changes several times a year
tulek [pass] timestamp #4: adding a month to January 31 has no single right answer
tulek [pass] timestamp #5: time zone abbreviations like CST are ambiguous across region
tulek [note] timestamp #6: leap seconds exist in UTC but most systems ignore them
tulek [pass] timestamp #7: ISO 8601 allows week dates and ordinal dates as well as cale
tulek [repair] timestamp #8: epoch timestamps can be seconds, milliseconds or microsecond
tulek [repair] timestamp #9: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

tulek only handles uptime measure for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
