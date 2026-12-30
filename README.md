# gugex

This repository holds gugex, a dependency-free TypeScript helper that makes ref lint on JSON documents predictable.

gugex: compact json utility for ref lint (typescript)


## Links

- [Releases](https://github.com/tahuq/ravam/releases) and [wiki](https://github.com/tahuq/ravam/wiki)

## Why

The tool exists because a UTF-8 byte order mark before the first brace breaks many strict parsers. A related trap is that key order is not significant, so canonical output needs an explicit sort.

## Usage

```sh
npx gugex input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- NaN and Infinity are not valid JSON even though JavaScript can print them.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.
- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.
- Deeply nested arrays can exhaust a recursive parser's stack.

## Install

```sh
npm install github:tahuq/ravam
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N documents |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Limitations

It does not try to repair every malformed document; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

A UTF-8 byte order mark before the first brace breaks many strict parsers. Key order is not significant, so canonical output needs an explicit sort. NaN and Infinity are not valid JSON even though JavaScript can print them. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Deeply nested arrays can exhaust a recursive parser's stack.

## Example report

```
gugex: document 1: fix - a UTF-8 byte order mark before the first brace breaks many s
gugex: document 2: warn - key order is not significant, so canonical output needs an e
gugex: document 3: ok - NaN and Infinity are not valid JSON even though JavaScript c
gugex: document 4: fix - duplicate object keys are legal per RFC 8259 but most parser
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## Scope

gugex only handles ref lint for JSON documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
