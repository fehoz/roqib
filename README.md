# xovok

xovok is a small Python tool for spf fix on network identifiers: it reads input, reports what it finds, and exits with a clear status code.

xovok: compact net utility for spf fix (python)


## Links

- [Releases](https://github.com/fehoz/roqib/releases) and [wiki](https://github.com/fehoz/roqib/wiki)

## Why

The tool exists because private and reserved ranges change slowly but do change (RFC 6890 and successors). A related trap is that leading zeros in dotted IPv4 are octal to some libraries.

## Usage

```sh
python -m xovok input.net
```

Or from code:

```python
from main import run

status = run(["--strict", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Zone identifiers such as %eth0 are part of link-local IPv6 text.
- IPv6 addresses have several valid textual forms for the same value.
- CIDR blocks with host bits set are accepted by some tools and rejected by others.

## Install

```sh
pip install git+https://github.com/fehoz/roqib
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N records |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Private and reserved ranges change slowly but do change (RFC 6890 and successors). Leading zeros in dotted IPv4 are octal to some libraries. Zone identifiers such as %eth0 are part of link-local IPv6 text. IPv6 addresses have several valid textual forms for the same value. CIDR blocks with host bits set are accepted by some tools and rejected by others. 4-byte ASNs can be written as plain integers or in asdot notation.

## Example report

```
xovok: record 1: fix - private and reserved ranges change slowly but do change (RFC
xovok: record 2: warn - leading zeros in dotted IPv4 are octal to some libraries
xovok: record 3: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
xovok: record 4: fix - IPv6 addresses have several valid textual forms for the same
xovok: record 5: ok - CIDR blocks with host bits set are accepted by some tools an
xovok: record 6: ok - 4-byte ASNs can be written as plain integers or in asdot not
xovok: record 7: ok - private and reserved ranges change slowly but do change (RFC
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
