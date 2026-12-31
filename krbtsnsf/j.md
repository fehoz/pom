# gotom

I wrote gotom after the third time nanosec survey in dates and durations broke a release; it is one TypeScript file.

gotom - nanosec survey for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/pom/releases) and [wiki](https://github.com/fehoz/pom/wiki)

## Motivation

The short version: the IANA time zone database changes several times a year. Also, adding a month to January 31 has no single right answer.

## Running it

```sh
npx gotom sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- Time zone abbreviations like CST are ambiguous across regions.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Getting it

```sh
npm install github:fehoz/pom
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Sample output

```
gotom [repair] timestamp #1: the IANA time zone database changes several times a year
gotom [repair] timestamp #2: adding a month to January 31 has no single right answer
gotom [repair] timestamp #3: leap seconds exist in UTC but most systems ignore them
gotom [note] timestamp #4: epoch timestamps can be seconds, milliseconds or microsecond
gotom [note] timestamp #5: time zone abbreviations like CST are ambiguous across region
gotom [note] timestamp #6: ISO 8601 allows week dates and ordinal dates as well as cale
gotom [note] timestamp #7: the IANA time zone database changes several times a year
gotom [repair] timestamp #8: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

gotom only handles nanosec survey for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
