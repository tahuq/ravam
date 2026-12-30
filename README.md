# fatat

This repository holds fatat, a dependency-free Python helper that makes ragged map on CSV files predictable.

fatat: compact csv utility for ragged map (python)


## Links

- [Releases](https://github.com/tahuq/ravam/releases) and [wiki](https://github.com/tahuq/ravam/wiki)

## Why

The tool exists because empty trailing columns change the field count per row. A related trap is that numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Install

```sh
pip install git+https://github.com/tahuq/ravam
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m fatat input.csv
```

Or from code:

```python
from main import run

status = run(["--report", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N rows |

## Edge cases it handles

- Mixed line endings appear when files are concatenated.
- Header names often differ only in case, spaces or punctuation.
- RFC 4180 is followed loosely; quoted newlines inside fields are common.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my CSV files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It does not try to repair every malformed row; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Empty trailing columns change the field count per row. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Mixed line endings appear when files are concatenated. Header names often differ only in case, spaces or punctuation. RFC 4180 is followed loosely; quoted newlines inside fields are common. Excel adds a BOM and may use semicolons in some locales.

## Example report

```
fatat: row 1: ok - empty trailing columns change the field count per row
fatat: row 2: fix - numeric-looking IDs lose leading zeros when opened in spread
fatat: row 3: warn - mixed line endings appear when files are concatenated
fatat: row 4: ok - header names often differ only in case, spaces or punctuatio
fatat: row 5: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
fatat: row 6: ok - Excel adds a BOM and may use semicolons in some locales
fatat: row 7: ok - empty trailing columns change the field count per row
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
