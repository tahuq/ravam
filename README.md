# nicul

nicul is a small Python tool for collate fix on SQL statements: it reads input, reports what it finds, and exits with a clear status code.

nicul: compact sql utility for collate fix (python)


## Links

- [Releases](https://github.com/tahuq/ravam/releases) and [wiki](https://github.com/tahuq/ravam/wiki)

## Usage

```sh
python -m nicul input.sql
```

Or from code:

```python
from main import run

status = run(["--report", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, a trailing semicolon is optional in some clients and required in others. Second, NULL comparisons need IS NULL, not =.

## Install

```sh
pip install git+https://github.com/tahuq/ravam
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Keywords are case-insensitive but identifiers may not be.
- Comments can hide parts of a statement from naive splitters.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- String literals may contain semicolons.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N statements |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

A trailing semicolon is optional in some clients and required in others. NULL comparisons need IS NULL, not =. Keywords are case-insensitive but identifiers may not be. Comments can hide parts of a statement from naive splitters. Identifier quoting differs between dialects (double quotes, backticks, brackets). String literals may contain semicolons.

## Example report

```
nicul: statement 1: ok - a trailing semicolon is optional in some clients and require
nicul: statement 2: warn - NULL comparisons need IS NULL, not =
nicul: statement 3: fix - keywords are case-insensitive but identifiers may not be
nicul: statement 4: ok - comments can hide parts of a statement from naive splitters
nicul: statement 5: warn - identifier quoting differs between dialects (double quotes, 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
