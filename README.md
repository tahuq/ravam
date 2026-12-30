# zizuk

zizuk checks HTTP exchanges for tls scan problems and prints a short, stable report you can diff in CI.

zizuk: compact http utility for tls scan (python)


## Links

- [Releases](https://github.com/tahuq/ravam/releases) and [wiki](https://github.com/tahuq/ravam/wiki)

## Install

```sh
pip install git+https://github.com/tahuq/ravam
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m zizuk input.http
```

Or from code:

```python
from main import run

status = run(["--report", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

Two details cause most bugs here. First, a 304 response carries no body, so validators matter. Second, header names are case-insensitive but some proxies still mangle them.

## Edge cases it handles

- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- Vary: Origin is needed when the allowed origin depends on the request.
- A CORS preflight is only sent for non-simple methods or headers.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

A 304 response carries no body, so validators matter. Header names are case-insensitive but some proxies still mangle them. Access-Control-Allow-Origin cannot be '*' when credentials are included. Vary: Origin is needed when the allowed origin depends on the request. A CORS preflight is only sent for non-simple methods or headers. Redirects drop or keep the method depending on the status code.

## Example report

```
zizuk: request 1: warn - a 304 response carries no body, so validators matter
zizuk: request 2: warn - header names are case-insensitive but some proxies still man
zizuk: request 3: fix - Access-Control-Allow-Origin cannot be '*' when credentials a
zizuk: request 4: fix - Vary: Origin is needed when the allowed origin depends on th
zizuk: request 5: ok - a CORS preflight is only sent for non-simple methods or head
zizuk: request 6: warn - redirects drop or keep the method depending on the status co
zizuk: request 7: ok - a 304 response carries no body, so validators matter
zizuk: request 8: ok - header names are case-insensitive but some proxies still man
zizuk: request 9: ok - Access-Control-Allow-Origin cannot be '*' when credentials a
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
