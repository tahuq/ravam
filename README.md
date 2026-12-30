# hupew

This repository holds hupew, a dependency-free Python helper that makes mime sort on HTTP exchanges predictable.

hupew: compact http utility for mime sort (python)


## Links

- [Releases](https://github.com/tahuq/ravam/releases) and [wiki](https://github.com/tahuq/ravam/wiki)

## Install

```sh
pip install git+https://github.com/tahuq/ravam
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m hupew input.http
```

Or from code:

```python
from main import run

status = run(["--fix", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N requests |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |

## Why

The tool exists because Vary: Origin is needed when the allowed origin depends on the request. A related trap is that Access-Control-Allow-Origin cannot be '*' when credentials are included.

## Edge cases it handles

- Header names are case-insensitive but some proxies still mangle them.
- A 304 response carries no body, so validators matter.
- Redirects drop or keep the method depending on the status code.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Vary: Origin is needed when the allowed origin depends on the request. Access-Control-Allow-Origin cannot be '*' when credentials are included. Header names are case-insensitive but some proxies still mangle them. A 304 response carries no body, so validators matter. Redirects drop or keep the method depending on the status code. A CORS preflight is only sent for non-simple methods or headers.

## Example report

```
hupew: request 1: ok - Vary: Origin is needed when the allowed origin depends on th
hupew: request 2: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
hupew: request 3: ok - header names are case-insensitive but some proxies still man
hupew: request 4: fix - a 304 response carries no body, so validators matter
hupew: request 5: warn - redirects drop or keep the method depending on the status co
hupew: request 6: ok - a CORS preflight is only sent for non-simple methods or head
hupew: request 7: fix - Vary: Origin is needed when the allowed origin depends on th
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
