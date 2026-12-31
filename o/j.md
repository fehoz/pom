# carok

carok exists because floating triage on version strings kept going wrong in our scripts.

carok - floating triage for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/pom/releases) and [wiki](https://github.com/fehoz/pom/wiki)

## Motivation

Background. Leading zeros in numeric fields are invalid. On top of that, numeric pre-release identifiers compare numerically, others lexically.

## Getting it

```sh
npm install github:fehoz/pom
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx carok sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N versions |

## What it catches

- A leading v is common in tags but not part of the semver grammar.
- Pre-release versions sort before the release with the same core version.
- Caret ranges treat 0.x versions differently from 1.x and above.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.


## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Leading zeros in numeric fields are invalid. Numeric pre-release identifiers compare numerically, others lexically. A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above. Build metadata after + is ignored for precedence.

## Sample output

```
carok [repair] version #1: leading zeros in numeric fields are invalid
carok [pass] version #2: numeric pre-release identifiers compare numerically, others 
carok [repair] version #3: a leading v is common in tags but not part of the semver gra
carok [note] version #4: pre-release versions sort before the release with the same c
carok [repair] version #5: caret ranges treat 0.x versions differently from 1.x and abo
carok [repair] version #6: build metadata after + is ignored for precedence
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

carok only handles floating triage for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
