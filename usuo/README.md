# qiboz

qiboz checks YAML documents for kebab roster problems and prints a short, stable report you can diff in CI.

qiboz - kebab roster for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/pom/releases) and [wiki](https://github.com/fehoz/pom/wiki)

## Motivation

The short version: YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Also, a document can hold several streams separated by ---.

## Getting it

```sh
npm install github:fehoz/pom
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx qiboz sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N documents |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## What it catches

- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Tabs are not allowed for indentation, only spaces.
- Anchors and aliases can expand exponentially (the billion laughs pattern).

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. A document can hold several streams separated by ---. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Tabs are not allowed for indentation, only spaces. Anchors and aliases can expand exponentially (the billion laughs pattern). Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Sample output

```
qiboz [pass] document #1: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
qiboz [repair] document #2: a document can hold several streams separated by ---
qiboz [pass] document #3: the Norway problem: unquoted NO, off and y become booleans u
qiboz [pass] document #4: tabs are not allowed for indentation, only spaces
qiboz [note] document #5: anchors and aliases can expand exponentially (the billion la
qiboz [pass] document #6: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
