# sumef

sumef checks HTTP exchanges for gzip summary problems and prints a short, stable report you can diff in CI.

sumef: compact http utility for gzip summary (python)


## Links

- [Releases](https://github.com/tahuq/ravam/releases) and [wiki](https://github.com/tahuq/ravam/wiki)

## Usage

```sh
python -m sumef input.http
```

Or from code:

```python
from main import run

status = run(["--fix", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, header names are case-insensitive but some proxies still mangle them. Second, redirects drop or keep the method depending on the status code.

## Install

```sh
pip install git+https://github.com/tahuq/ravam
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- A 304 response carries no body, so validators matter.
- Vary: Origin is needed when the allowed origin depends on the request.
- A CORS preflight is only sent for non-simple methods or headers.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N requests |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.


## Contributing

Small pull requests with a test case are welcome.

## Background

Header names are case-insensitive but some proxies still mangle them. Redirects drop or keep the method depending on the status code. Access-Control-Allow-Origin cannot be '*' when credentials are included. A 304 response carries no body, so validators matter. Vary: Origin is needed when the allowed origin depends on the request. A CORS preflight is only sent for non-simple methods or headers.

## Example report

```
sumef: request 1: ok - header names are case-insensitive but some proxies still man
sumef: request 2: fix - redirects drop or keep the method depending on the status co
sumef: request 3: fix - Access-Control-Allow-Origin cannot be '*' when credentials a
sumef: request 4: warn - a 304 response carries no body, so validators matter
sumef: request 5: fix - Vary: Origin is needed when the allowed origin depends on th
sumef: request 6: fix - a CORS preflight is only sent for non-simple methods or head
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
