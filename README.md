# zuhuj

zuhuj checks log files for trace fix problems and prints a short, stable report you can diff in CI.

zuhuj: compact log utility for trace fix (python)


## Links

- [Releases](https://github.com/tahuq/ravam/releases) and [wiki](https://github.com/tahuq/ravam/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: trace IDs may be hex, UUIDs or base64 depending on the tracer, and time zones are often implied rather than written.

## Usage

```sh
python -m zuhuj input.log
```

Or from code:

```python
from main import run

status = run(["--strict", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Multi-line stack traces break line-oriented tools.
- Log rotation can split one event across two files.
- Timestamps come in several formats in the same file once services are mixed.

## Install

```sh
pip install git+https://github.com/tahuq/ravam
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N lines |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Trace IDs may be hex, UUIDs or base64 depending on the tracer. Time zones are often implied rather than written. Multi-line stack traces break line-oriented tools. Log rotation can split one event across two files. Timestamps come in several formats in the same file once services are mixed. ANSI colour codes end up in files when a TTY is detected wrongly.

## Example report

```
zuhuj: line 1: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
zuhuj: line 2: fix - time zones are often implied rather than written
zuhuj: line 3: warn - multi-line stack traces break line-oriented tools
zuhuj: line 4: ok - log rotation can split one event across two files
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

## Scope

zuhuj only handles trace fix for log files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest line that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
