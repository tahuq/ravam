# maloc

maloc checks log files for trace diff problems and prints a short, stable report you can diff in CI.

maloc: compact log utility for trace diff (python)


## Links

- [Releases](https://github.com/tahuq/ravam/releases) and [wiki](https://github.com/tahuq/ravam/wiki)

## Usage

```sh
python -m maloc input.log
```

Or from code:

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, timestamps come in several formats in the same file once services are mixed. Second, time zones are often implied rather than written.

## Install

```sh
pip install git+https://github.com/tahuq/ravam
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Trace IDs may be hex, UUIDs or base64 depending on the tracer.
- Log rotation can split one event across two files.
- Multi-line stack traces break line-oriented tools.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N lines |

## Limitations

It does not try to repair every malformed line; it reports what it cannot handle.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Small pull requests with a test case are welcome.

## Background

Timestamps come in several formats in the same file once services are mixed. Time zones are often implied rather than written. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Log rotation can split one event across two files. Multi-line stack traces break line-oriented tools. ANSI colour codes end up in files when a TTY is detected wrongly.

## Example report

```
maloc: line 1: warn - timestamps come in several formats in the same file once ser
maloc: line 2: ok - time zones are often implied rather than written
maloc: line 3: warn - trace IDs may be hex, UUIDs or base64 depending on the trace
maloc: line 4: warn - log rotation can split one event across two files
maloc: line 5: ok - multi-line stack traces break line-oriented tools
maloc: line 6: ok - ANSI colour codes end up in files when a TTY is detected wro
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

maloc only handles trace diff for log files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
