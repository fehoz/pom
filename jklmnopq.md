# bumaj

bumaj is a TypeScript utility that inspects measured quantities for ounce survey issues and returns a precise exit code.

bumaj - ounce survey for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/pom/releases) and [wiki](https://github.com/fehoz/pom/wiki)

## Running it

```sh
npx bumaj sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: kB means 1000 bytes and KiB means 1024, and tools mix them freely. Also, floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:fehoz/pom
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- US customary and imperial gallons differ by about 20 percent.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Dimensionless ratios still need a stated base to compare.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare.

## Sample output

```
bumaj [repair] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
bumaj [repair] quantity #2: floating-point rounding makes repeated unit conversion drift
bumaj [note] quantity #3: the abbreviation m can mean metre or minute depending on con
bumaj [repair] quantity #4: US customary and imperial gallons differ by about 20 percent
bumaj [note] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
bumaj [pass] quantity #6: dimensionless ratios still need a stated base to compare
bumaj [repair] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
