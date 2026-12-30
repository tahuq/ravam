# qoveq

This repository holds qoveq, a dependency-free Python helper that makes lock fix on SQL statements predictable.

qoveq: compact sql utility for lock fix (python)


## Links

- [Releases](https://github.com/tahuq/ravam/releases) and [wiki](https://github.com/tahuq/ravam/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: identifier quoting differs between dialects (double quotes, backticks, brackets), and NULL comparisons need IS NULL, not =.

## Install

```sh
pip install git+https://github.com/tahuq/ravam
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m qoveq input.sql
```

Or from code:

```python
from main import run

status = run(["--strict", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N statements |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- A trailing semicolon is optional in some clients and required in others.
- String literals may contain semicolons.
- Comments can hide parts of a statement from naive splitters.

## FAQ

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Identifier quoting differs between dialects (double quotes, backticks, brackets). NULL comparisons need IS NULL, not =. A trailing semicolon is optional in some clients and required in others. String literals may contain semicolons. Comments can hide parts of a statement from naive splitters. Keywords are case-insensitive but identifiers may not be.

## Example report

```
qoveq: statement 1: warn - identifier quoting differs between dialects (double quotes, 
qoveq: statement 2: warn - NULL comparisons need IS NULL, not =
qoveq: statement 3: ok - a trailing semicolon is optional in some clients and require
qoveq: statement 4: warn - string literals may contain semicolons
qoveq: statement 5: warn - comments can hide parts of a statement from naive splitters
qoveq: statement 6: ok - keywords are case-insensitive but identifiers may not be
qoveq: statement 7: fix - identifier quoting differs between dialects (double quotes, 
qoveq: statement 8: warn - NULL comparisons need IS NULL, not =
qoveq: statement 9: ok - a trailing semicolon is optional in some clients and require
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
