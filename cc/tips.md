# lexib

lexib exists because numeric glance on version strings kept going wrong in our scripts.

lexib - numeric glance for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/pom/releases) and [wiki](https://github.com/fehoz/pom/wiki)

## Running it

```sh
npx lexib sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: leading zeros in numeric fields are invalid, while numeric pre-release identifiers compare numerically, others lexically.

## Getting it

```sh
npm install github:fehoz/pom
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- Build metadata after + is ignored for precedence.
- Pre-release versions sort before the release with the same core version.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Leading zeros in numeric fields are invalid. Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above. Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
lexib [note] version #1: leading zeros in numeric fields are invalid
lexib [note] version #2: numeric pre-release identifiers compare numerically, others 
lexib [pass] version #3: caret ranges treat 0.x versions differently from 1.x and abo
lexib [repair] version #4: build metadata after + is ignored for precedence
lexib [note] version #5: pre-release versions sort before the release with the same c
lexib [repair] version #6: a leading v is common in tags but not part of the semver gra
lexib [pass] version #7: leading zeros in numeric fields are invalid
lexib [note] version #8: numeric pre-release identifiers compare numerically, others 
lexib [pass] version #9: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
