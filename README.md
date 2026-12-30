# qobob

qobob is a small Python tool for slug trace on text strings: it reads input, reports what it finds, and exits with a clear status code.

qobob: compact text utility for slug trace (python)


## Links

- [Releases](https://github.com/tahuq/ravam/releases) and [wiki](https://github.com/tahuq/ravam/wiki)

## Install

```sh
pip install git+https://github.com/tahuq/ravam
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m qobob input.txt
```

Or from code:

```python
from main import run

status = run(["--fix", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N strings |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: whitespace includes more than space and tab in Unicode, and the longest common subsequence is quadratic in time without pruning.

## Edge cases it handles

- Case folding is not the same as lowercasing for some scripts.
- Grapheme clusters, not code points, are what users see as characters.
- A similarity ratio needs a stated denominator to be comparable.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## FAQ

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Whitespace includes more than space and tab in Unicode. The longest common subsequence is quadratic in time without pruning. Case folding is not the same as lowercasing for some scripts. Grapheme clusters, not code points, are what users see as characters. A similarity ratio needs a stated denominator to be comparable. Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Example report

```
qobob: string 1: ok - whitespace includes more than space and tab in Unicode
qobob: string 2: fix - the longest common subsequence is quadratic in time without 
qobob: string 3: warn - case folding is not the same as lowercasing for some scripts
qobob: string 4: warn - grapheme clusters, not code points, are what users see as ch
qobob: string 5: ok - a similarity ratio needs a stated denominator to be comparab
qobob: string 6: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
qobob: string 7: warn - whitespace includes more than space and tab in Unicode
qobob: string 8: fix - the longest common subsequence is quadratic in time without 
qobob: string 9: ok - case folding is not the same as lowercasing for some scripts
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
