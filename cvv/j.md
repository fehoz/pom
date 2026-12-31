# pekaf

pekaf is a TypeScript utility that inspects YAML documents for dedent checkup issues and returns a precise exit code.

pekaf - dedent checkup for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/pom/releases) and [wiki](https://github.com/fehoz/pom/wiki)

## Getting it

```sh
npm install github:fehoz/pom
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx pekaf sample.yaml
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
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N documents |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. On top of that, YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## What it catches

- Tabs are not allowed for indentation, only spaces.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- A document can hold several streams separated by ---.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Tabs are not allowed for indentation, only spaces. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Anchors and aliases can expand exponentially (the billion laughs pattern). A document can hold several streams separated by ---.

## Sample output

```
pekaf [note] document #1: the Norway problem: unquoted NO, off and y become booleans u
pekaf [pass] document #2: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
pekaf [note] document #3: tabs are not allowed for indentation, only spaces
pekaf [pass] document #4: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
pekaf [pass] document #5: anchors and aliases can expand exponentially (the billion la
pekaf [pass] document #6: a document can hold several streams separated by ---
pekaf [pass] document #7: the Norway problem: unquoted NO, off and y become booleans u
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

pekaf only handles dedent checkup for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
