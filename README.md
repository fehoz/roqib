# safej

safej is a small Python tool for bogon fix on network identifiers: it reads input, reports what it finds, and exits with a clear status code.

safej: compact net utility for bogon fix (python)


## Links

- [Releases](https://github.com/fehoz/roqib/releases) and [wiki](https://github.com/fehoz/roqib/wiki)

## Usage

```sh
python -m safej input.net
```

Or from code:

```python
from main import run

status = run(["--report", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, private and reserved ranges change slowly but do change (RFC 6890 and successors). Second, CIDR blocks with host bits set are accepted by some tools and rejected by others.

## Install

```sh
pip install git+https://github.com/fehoz/roqib
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- IPv6 addresses have several valid textual forms for the same value.
- Zone identifiers such as %eth0 are part of link-local IPv6 text.
- Leading zeros in dotted IPv4 are octal to some libraries.
- 4-byte ASNs can be written as plain integers or in asdot notation.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my network identifiers?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams records where the format allows, so memory stays roughly flat.


## Contributing

Small pull requests with a test case are welcome.

## Background

Private and reserved ranges change slowly but do change (RFC 6890 and successors). CIDR blocks with host bits set are accepted by some tools and rejected by others. IPv6 addresses have several valid textual forms for the same value. Zone identifiers such as %eth0 are part of link-local IPv6 text. Leading zeros in dotted IPv4 are octal to some libraries. 4-byte ASNs can be written as plain integers or in asdot notation.

## Example report

```
safej: record 1: ok - private and reserved ranges change slowly but do change (RFC
safej: record 2: warn - CIDR blocks with host bits set are accepted by some tools an
safej: record 3: fix - IPv6 addresses have several valid textual forms for the same
safej: record 4: warn - zone identifiers such as %eth0 are part of link-local IPv6 t
safej: record 5: warn - leading zeros in dotted IPv4 are octal to some libraries
safej: record 6: ok - 4-byte ASNs can be written as plain integers or in asdot not
safej: record 7: ok - private and reserved ranges change slowly but do change (RFC
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
