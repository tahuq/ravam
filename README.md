# jutuk

jutuk checks CSV files for ragged lint problems and prints a short, stable report you can diff in CI.

jutuk: compact csv utility for ragged lint (python)


## Links

- [Releases](https://github.com/tahuq/ravam/releases) and [wiki](https://github.com/tahuq/ravam/wiki)

## Usage

```sh
python -m jutuk input.csv
```

Or from code:

```python
from main import run

status = run(["--fix", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: empty trailing columns change the field count per row, and numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Install

```sh
pip install git+https://github.com/tahuq/ravam
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Excel adds a BOM and may use semicolons in some locales.
- Mixed line endings appear when files are concatenated.
- Header names often differ only in case, spaces or punctuation.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N rows |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It does not try to repair every malformed row; it reports what it cannot handle.

## FAQ

**Does it change my CSV files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Empty trailing columns change the field count per row. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Excel adds a BOM and may use semicolons in some locales. Mixed line endings appear when files are concatenated. Header names often differ only in case, spaces or punctuation. RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Example report

```
jutuk: row 1: ok - empty trailing columns change the field count per row
jutuk: row 2: warn - numeric-looking IDs lose leading zeros when opened in spread
jutuk: row 3: warn - Excel adds a BOM and may use semicolons in some locales
jutuk: row 4: ok - mixed line endings appear when files are concatenated
jutuk: row 5: warn - header names often differ only in case, spaces or punctuatio
jutuk: row 6: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
jutuk: row 7: warn - empty trailing columns change the field count per row
jutuk: row 8: ok - numeric-looking IDs lose leading zeros when opened in spread
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
