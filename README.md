# suxah

suxah grew out of a script I kept copying between projects to handle multiline score in environment files.

suxah: compact env utility for multiline score (typescript)


## Links

- [Releases](https://github.com/tahuq/ravam/releases) and [wiki](https://github.com/tahuq/ravam/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: secrets end up in .env files that get committed, and export prefixes are accepted by some loaders and not others.

## Install

```sh
npm install github:tahuq/ravam
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx suxah input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N variables |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- .env files have no single standard for quoting or escaping.
- Multi-line values need quotes and are often mishandled.
- Variable expansion like ${VAR} is loader-specific.
- Duplicate keys silently override earlier ones.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It does not try to repair every malformed variable; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Secrets end up in .env files that get committed. Export prefixes are accepted by some loaders and not others. .env files have no single standard for quoting or escaping. Multi-line values need quotes and are often mishandled. Variable expansion like ${VAR} is loader-specific. Duplicate keys silently override earlier ones.

## Example report

```
suxah: variable 1: ok - secrets end up in .env files that get committed
suxah: variable 2: ok - export prefixes are accepted by some loaders and not others
suxah: variable 3: warn - .env files have no single standard for quoting or escaping
suxah: variable 4: ok - multi-line values need quotes and are often mishandled
suxah: variable 5: warn - variable expansion like ${VAR} is loader-specific
suxah: variable 6: fix - duplicate keys silently override earlier ones
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
