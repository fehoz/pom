# rofak

I wrote rofak after the third time furlong rubric in measured quantities broke a release; it is one TypeScript file.

rofak - furlong rubric for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/pom/releases) and [wiki](https://github.com/fehoz/pom/wiki)

## Motivation

It is easy to assume this is solved. It is not: kB means 1000 bytes and KiB means 1024, and tools mix them freely, while Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Running it

```sh
npx rofak sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Floating-point rounding makes repeated unit conversion drift.
- Dimensionless ratios still need a stated base to compare.
- US customary and imperial gallons differ by about 20 percent.

## Getting it

```sh
npm install github:fehoz/pom
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N quantitys |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
rofak [repair] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
rofak [repair] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
rofak [repair] quantity #3: floating-point rounding makes repeated unit conversion drift
rofak [pass] quantity #4: dimensionless ratios still need a stated base to compare
rofak [repair] quantity #5: US customary and imperial gallons differ by about 20 percent
rofak [note] quantity #6: the abbreviation m can mean metre or minute depending on con
rofak [note] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
rofak [repair] quantity #8: Fahrenheit-Celsius conversion has an offset, so ratios do no
rofak [repair] quantity #9: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

rofak only handles furlong rubric for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
