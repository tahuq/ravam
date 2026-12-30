# divaq

divaq is a small Python tool for ipv4 scan on network identifiers: it reads input, reports what it finds, and exits with a clear status code.

divaq: compact net utility for ipv4 scan (python)


## Links

- [Releases](https://github.com/tahuq/ravam/releases) and [wiki](https://github.com/tahuq/ravam/wiki)

## Why

The tool exists because leading zeros in dotted IPv4 are octal to some libraries. A related trap is that private and reserved ranges change slowly but do change (RFC 6890 and successors).

## Usage

```sh
python -m divaq input.net
```

Or from code:

```python
from main import run

status = run(["--fix", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- IPv6 addresses have several valid textual forms for the same value.
- 4-byte ASNs can be written as plain integers or in asdot notation.
- Zone identifiers such as %eth0 are part of link-local IPv6 text.
- CIDR blocks with host bits set are accepted by some tools and rejected by others.

## Install

```sh
pip install git+https://github.com/tahuq/ravam
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N records |
| `--fix` | write a corrected copy next to the input |

## Limitations

It does not try to repair every malformed record; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Leading zeros in dotted IPv4 are octal to some libraries. Private and reserved ranges change slowly but do change (RFC 6890 and successors). IPv6 addresses have several valid textual forms for the same value. 4-byte ASNs can be written as plain integers or in asdot notation. Zone identifiers such as %eth0 are part of link-local IPv6 text. CIDR blocks with host bits set are accepted by some tools and rejected by others.

## Example report

```
divaq: record 1: ok - leading zeros in dotted IPv4 are octal to some libraries
divaq: record 2: warn - private and reserved ranges change slowly but do change (RFC
divaq: record 3: warn - IPv6 addresses have several valid textual forms for the same
divaq: record 4: warn - 4-byte ASNs can be written as plain integers or in asdot not
divaq: record 5: warn - zone identifiers such as %eth0 are part of link-local IPv6 t
divaq: record 6: fix - CIDR blocks with host bits set are accepted by some tools an
divaq: record 7: fix - leading zeros in dotted IPv4 are octal to some libraries
divaq: record 8: fix - private and reserved ranges change slowly but do change (RFC
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
