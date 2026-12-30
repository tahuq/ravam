# gawup

gawup grew out of a script I kept copying between projects to handle ngram sort in text strings.

gawup: compact text utility for ngram sort (python)


## Links

- [Releases](https://github.com/tahuq/ravam/releases) and [wiki](https://github.com/tahuq/ravam/wiki)

## Usage

```sh
python -m gawup input.txt
```

Or from code:

```python
from main import run

status = run(["--report", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because the longest common subsequence is quadratic in time without pruning. A related trap is that a similarity ratio needs a stated denominator to be comparable.

## Install

```sh
pip install git+https://github.com/tahuq/ravam
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Unicode normalization (NFC vs NFD) changes byte-level comparisons.
- Whitespace includes more than space and tab in Unicode.
- Case folding is not the same as lowercasing for some scripts.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N strings |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my text strings?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

The longest common subsequence is quadratic in time without pruning. A similarity ratio needs a stated denominator to be comparable. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Whitespace includes more than space and tab in Unicode. Case folding is not the same as lowercasing for some scripts. Grapheme clusters, not code points, are what users see as characters.

## Example report

```
gawup: string 1: fix - the longest common subsequence is quadratic in time without 
gawup: string 2: warn - a similarity ratio needs a stated denominator to be comparab
gawup: string 3: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
gawup: string 4: fix - whitespace includes more than space and tab in Unicode
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
