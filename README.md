# xopef

xopef grew out of a script I kept copying between projects to handle pointer guard in JSON documents.

xopef: compact json utility for pointer guard (typescript)


## Links

- [Releases](https://github.com/tahuq/ravam/releases) and [wiki](https://github.com/tahuq/ravam/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: duplicate object keys are legal per RFC 8259 but most parsers keep only the last one, and NaN and Infinity are not valid JSON even though JavaScript can print them.

## Install

```sh
npm install github:tahuq/ravam
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx xopef input.json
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
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- Key order is not significant, so canonical output needs an explicit sort.
- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.
- A UTF-8 byte order mark before the first brace breaks many strict parsers.

## FAQ

**Does it change my JSON documents?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams documents where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. NaN and Infinity are not valid JSON even though JavaScript can print them. Key order is not significant, so canonical output needs an explicit sort. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. A UTF-8 byte order mark before the first brace breaks many strict parsers. Deeply nested arrays can exhaust a recursive parser's stack.

## Example report

```
xopef: document 1: warn - duplicate object keys are legal per RFC 8259 but most parser
xopef: document 2: warn - NaN and Infinity are not valid JSON even though JavaScript c
xopef: document 3: fix - key order is not significant, so canonical output needs an e
xopef: document 4: fix - integers above 2^53 lose precision when parsed as IEEE-754 d
xopef: document 5: fix - a UTF-8 byte order mark before the first brace breaks many s
xopef: document 6: fix - deeply nested arrays can exhaust a recursive parser's stack
xopef: document 7: warn - duplicate object keys are legal per RFC 8259 but most parser
xopef: document 8: fix - NaN and Infinity are not valid JSON even though JavaScript c
xopef: document 9: fix - key order is not significant, so canonical output needs an e
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
