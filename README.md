# solep

solep is a small Python tool for header trace on CSV files: it reads input, reports what it finds, and exits with a clear status code.

solep: compact csv utility for header trace (python)


## Links

- [Releases](https://github.com/tahuq/ravam/releases) and [wiki](https://github.com/tahuq/ravam/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: numeric-looking IDs lose leading zeros when opened in spreadsheets, and Excel adds a BOM and may use semicolons in some locales.

## Install

```sh
pip install git+https://github.com/tahuq/ravam
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m solep input.csv
```

Or from code:

```python
from main import run

status = run(["--fix", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N rows |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- Header names often differ only in case, spaces or punctuation.
- Mixed line endings appear when files are concatenated.
- RFC 4180 is followed loosely; quoted newlines inside fields are common.
- Empty trailing columns change the field count per row.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams rows where the format allows, so memory stays roughly flat.

**Does it change my CSV files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Numeric-looking IDs lose leading zeros when opened in spreadsheets. Excel adds a BOM and may use semicolons in some locales. Header names often differ only in case, spaces or punctuation. Mixed line endings appear when files are concatenated. RFC 4180 is followed loosely; quoted newlines inside fields are common. Empty trailing columns change the field count per row.

## Example report

```
solep: row 1: ok - numeric-looking IDs lose leading zeros when opened in spread
solep: row 2: fix - Excel adds a BOM and may use semicolons in some locales
solep: row 3: ok - header names often differ only in case, spaces or punctuatio
solep: row 4: ok - mixed line endings appear when files are concatenated
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
