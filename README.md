# hurog

hurog checks HTTP exchanges for vary stats problems and prints a short, stable report you can diff in CI.

hurog: compact http utility for vary stats (python)


## Links

- [Releases](https://github.com/fehoz/roqib/releases) and [wiki](https://github.com/fehoz/roqib/wiki)

## Usage

```sh
python -m hurog input.http
```

Or from code:

```python
from main import run

status = run(["--fix", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: header names are case-insensitive but some proxies still mangle them, and a 304 response carries no body, so validators matter.

## Install

```sh
pip install git+https://github.com/fehoz/roqib
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- A CORS preflight is only sent for non-simple methods or headers.
- Redirects drop or keep the method depending on the status code.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N requests |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

Header names are case-insensitive but some proxies still mangle them. A 304 response carries no body, so validators matter. Access-Control-Allow-Origin cannot be '*' when credentials are included. A CORS preflight is only sent for non-simple methods or headers. Redirects drop or keep the method depending on the status code. Vary: Origin is needed when the allowed origin depends on the request.

## Example report

```
hurog: request 1: fix - header names are case-insensitive but some proxies still man
hurog: request 2: fix - a 304 response carries no body, so validators matter
hurog: request 3: fix - Access-Control-Allow-Origin cannot be '*' when credentials a
hurog: request 4: fix - a CORS preflight is only sent for non-simple methods or head
hurog: request 5: ok - redirects drop or keep the method depending on the status co
hurog: request 6: warn - Vary: Origin is needed when the allowed origin depends on th
hurog: request 7: fix - header names are case-insensitive but some proxies still man
hurog: request 8: fix - a 304 response carries no body, so validators matter
hurog: request 9: fix - Access-Control-Allow-Origin cannot be '*' when credentials a
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
