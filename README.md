# laciz

laciz checks SQL statements for vacuum diff problems and prints a short, stable report you can diff in CI.

laciz: compact sql utility for vacuum diff (python)


## Links

- [Releases](https://github.com/tahuq/ravam/releases) and [wiki](https://github.com/tahuq/ravam/wiki)

## Install

```sh
pip install git+https://github.com/tahuq/ravam
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m laciz input.sql
```

Or from code:

```python
from main import run

status = run(["--fix", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N statements |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |

## Why

The tool exists because a trailing semicolon is optional in some clients and required in others. A related trap is that identifier quoting differs between dialects (double quotes, backticks, brackets).

## Edge cases it handles

- Keywords are case-insensitive but identifiers may not be.
- Comments can hide parts of a statement from naive splitters.
- NULL comparisons need IS NULL, not =.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

A trailing semicolon is optional in some clients and required in others. Identifier quoting differs between dialects (double quotes, backticks, brackets). Keywords are case-insensitive but identifiers may not be. Comments can hide parts of a statement from naive splitters. NULL comparisons need IS NULL, not =. String literals may contain semicolons.

## Example report

```
laciz: statement 1: warn - a trailing semicolon is optional in some clients and require
laciz: statement 2: fix - identifier quoting differs between dialects (double quotes, 
laciz: statement 3: fix - keywords are case-insensitive but identifiers may not be
laciz: statement 4: fix - comments can hide parts of a statement from naive splitters
laciz: statement 5: ok - NULL comparisons need IS NULL, not =
laciz: statement 6: fix - string literals may contain semicolons
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
