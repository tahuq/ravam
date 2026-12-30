# kubor

kubor now covers rofunem, lafezef and nitizoz, and it is still the one small tool for this job that is easy to read and test.

kubor: compact sql utility for explain map (python)


## Links

- [Releases](https://github.com/tahuq/ravam/releases) and [wiki](https://github.com/tahuq/ravam/wiki)

## Why

The tool exists because string literals may contain semicolons. A related trap is that identifier quoting differs between dialects (double quotes, backticks, brackets).

## Usage

```sh
python -m kubor input.sql
```

Or from code:

```python
from main import run

status = run(["--report", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Keywords are case-insensitive but identifiers may not be.
- NULL comparisons need IS NULL, not =.
- Comments can hide parts of a statement from naive splitters.

## Install

```sh
pip install git+https://github.com/tahuq/ravam
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

String literals may contain semicolons. Identifier quoting differs between dialects (double quotes, backticks, brackets). Keywords are case-insensitive but identifiers may not be. NULL comparisons need IS NULL, not =. Comments can hide parts of a statement from naive splitters. A trailing semicolon is optional in some clients and required in others.

## Example report

```
kubor: statement 1: warn - string literals may contain semicolons
kubor: statement 2: warn - identifier quoting differs between dialects (double quotes, 
kubor: statement 3: fix - keywords are case-insensitive but identifiers may not be
kubor: statement 4: fix - NULL comparisons need IS NULL, not =
kubor: statement 5: ok - comments can hide parts of a statement from naive splitters
kubor: statement 6: fix - a trailing semicolon is optional in some clients and require
kubor: statement 7: warn - string literals may contain semicolons
kubor: statement 8: fix - identifier quoting differs between dialects (double quotes, 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## Scope

kubor only handles explain map for SQL statements. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
