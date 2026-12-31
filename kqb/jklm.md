# resah

resah exists because ambiguity rubric on YAML documents kept going wrong in our scripts.

resah - ambiguity rubric for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/pom/releases) and [wiki](https://github.com/fehoz/pom/wiki)

## Getting it

```sh
npm install github:fehoz/pom
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx resah sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N documents |

## Motivation

Background. A document can hold several streams separated by ---. On top of that, the Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## What it catches

- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- Tabs are not allowed for indentation, only spaces.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

A document can hold several streams separated by ---. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Tabs are not allowed for indentation, only spaces. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Anchors and aliases can expand exponentially (the billion laughs pattern).

## Sample output

```
resah [repair] document #1: a document can hold several streams separated by ---
resah [note] document #2: the Norway problem: unquoted NO, off and y become booleans u
resah [note] document #3: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
resah [note] document #4: tabs are not allowed for indentation, only spaces
resah [repair] document #5: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
resah [pass] document #6: anchors and aliases can expand exponentially (the billion la
resah [repair] document #7: a document can hold several streams separated by ---
resah [pass] document #8: the Norway problem: unquoted NO, off and y become booleans u
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

resah only handles ambiguity rubric for YAML documents. Anything else is left to other tools.
