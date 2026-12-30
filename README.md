# sosar

sosar now covers ribepab, mozupiv and netusar, and it is still the one small tool for this job that is easy to read and test.

sosar: compact http utility for keepalive diff (python)


## Links

- [Releases](https://github.com/tahuq/ravam/releases) and [wiki](https://github.com/tahuq/ravam/wiki)

## Install

```sh
pip install git+https://github.com/tahuq/ravam
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m sosar input.http
```

Or from code:

```python
from main import run

status = run(["--strict", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N requests |

## Why

The tool exists because a CORS preflight is only sent for non-simple methods or headers. A related trap is that redirects drop or keep the method depending on the status code.

## Edge cases it handles

- A 304 response carries no body, so validators matter.
- Vary: Origin is needed when the allowed origin depends on the request.
- Header names are case-insensitive but some proxies still mangle them.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

A CORS preflight is only sent for non-simple methods or headers. Redirects drop or keep the method depending on the status code. A 304 response carries no body, so validators matter. Vary: Origin is needed when the allowed origin depends on the request. Header names are case-insensitive but some proxies still mangle them. Access-Control-Allow-Origin cannot be '*' when credentials are included.

## Example report

```
sosar: request 1: warn - a CORS preflight is only sent for non-simple methods or head
sosar: request 2: warn - redirects drop or keep the method depending on the status co
sosar: request 3: ok - a 304 response carries no body, so validators matter
sosar: request 4: warn - Vary: Origin is needed when the allowed origin depends on th
sosar: request 5: warn - header names are case-insensitive but some proxies still man
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
