# nubux

I wrote nubux after the third time octet rating in version strings broke a release; it is one TypeScript file.

nubux - octet rating for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/pom/releases) and [wiki](https://github.com/fehoz/pom/wiki)

## Motivation

Background. Numeric pre-release identifiers compare numerically, others lexically. On top of that, leading zeros in numeric fields are invalid.

## Running it

```sh
npx nubux sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- Build metadata after + is ignored for precedence.
- A leading v is common in tags but not part of the semver grammar.
- Pre-release versions sort before the release with the same core version.

## Getting it

```sh
npm install github:fehoz/pom
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above. Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version.

## Sample output

```
nubux [note] version #1: numeric pre-release identifiers compare numerically, others 
nubux [pass] version #2: leading zeros in numeric fields are invalid
nubux [repair] version #3: caret ranges treat 0.x versions differently from 1.x and abo
nubux [repair] version #4: build metadata after + is ignored for precedence
nubux [note] version #5: a leading v is common in tags but not part of the semver gra
nubux [repair] version #6: pre-release versions sort before the release with the same c
nubux [repair] version #7: numeric pre-release identifiers compare numerically, others 
nubux [pass] version #8: leading zeros in numeric fields are invalid
nubux [repair] version #9: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

nubux only handles octet rating for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
