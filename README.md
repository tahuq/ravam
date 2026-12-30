# vadic

vadic grew out of a script I kept copying between projects to handle array score in JSON documents.

vadic: compact json utility for array score (typescript)


## Links

- [Releases](https://github.com/tahuq/ravam/releases) and [wiki](https://github.com/tahuq/ravam/wiki)

## Install

```sh
npm install github:tahuq/ravam
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx vadic input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N documents |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

The tool exists because NaN and Infinity are not valid JSON even though JavaScript can print them. A related trap is that deeply nested arrays can exhaust a recursive parser's stack.

## Edge cases it handles

- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.
- A UTF-8 byte order mark before the first brace breaks many strict parsers.
- Key order is not significant, so canonical output needs an explicit sort.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams documents where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

NaN and Infinity are not valid JSON even though JavaScript can print them. Deeply nested arrays can exhaust a recursive parser's stack. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. A UTF-8 byte order mark before the first brace breaks many strict parsers. Key order is not significant, so canonical output needs an explicit sort.

## Example report

```
vadic: document 1: warn - NaN and Infinity are not valid JSON even though JavaScript c
vadic: document 2: ok - deeply nested arrays can exhaust a recursive parser's stack
vadic: document 3: ok - integers above 2^53 lose precision when parsed as IEEE-754 d
vadic: document 4: fix - duplicate object keys are legal per RFC 8259 but most parser
vadic: document 5: warn - a UTF-8 byte order mark before the first brace breaks many s
vadic: document 6: ok - key order is not significant, so canonical output needs an e
vadic: document 7: ok - NaN and Infinity are not valid JSON even though JavaScript c
vadic: document 8: warn - deeply nested arrays can exhaust a recursive parser's stack
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
