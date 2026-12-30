# zexat

zexat now covers difoban, gapalas and gemoles, and it is still the one small tool for this job that is easy to read and test.

zexat: compact text utility for bidi stats (python)


## Links

- [Releases](https://github.com/tahuq/ravam/releases) and [wiki](https://github.com/tahuq/ravam/wiki)

## Install

```sh
pip install git+https://github.com/tahuq/ravam
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m zexat input.txt
```

Or from code:

```python
from main import run

status = run(["--strict", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N strings |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: a similarity ratio needs a stated denominator to be comparable, and grapheme clusters, not code points, are what users see as characters.

## Edge cases it handles

- Case folding is not the same as lowercasing for some scripts.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons.
- The longest common subsequence is quadratic in time without pruning.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

A similarity ratio needs a stated denominator to be comparable. Grapheme clusters, not code points, are what users see as characters. Case folding is not the same as lowercasing for some scripts. Unicode normalization (NFC vs NFD) changes byte-level comparisons. The longest common subsequence is quadratic in time without pruning. Whitespace includes more than space and tab in Unicode.

## Example report

```
zexat: string 1: fix - a similarity ratio needs a stated denominator to be comparab
zexat: string 2: ok - grapheme clusters, not code points, are what users see as ch
zexat: string 3: warn - case folding is not the same as lowercasing for some scripts
zexat: string 4: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
zexat: string 5: warn - the longest common subsequence is quadratic in time without 
zexat: string 6: ok - whitespace includes more than space and tab in Unicode
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
