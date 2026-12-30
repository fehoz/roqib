# mubiq

This repository holds mubiq, a dependency-free Python helper that makes err lint on log files predictable.

mubiq: compact log utility for err lint (python)


## Links

- [Releases](https://github.com/fehoz/roqib/releases) and [wiki](https://github.com/fehoz/roqib/wiki)

## Why

The tool exists because multi-line stack traces break line-oriented tools. A related trap is that timestamps come in several formats in the same file once services are mixed.

## Usage

```sh
python -m mubiq input.log
```

Or from code:

```python
from main import run

status = run(["--strict", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Log rotation can split one event across two files.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.
- ANSI colour codes end up in files when a TTY is detected wrongly.

## Install

```sh
pip install git+https://github.com/fehoz/roqib
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |

## Limitations

It does not try to repair every malformed line; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Multi-line stack traces break line-oriented tools. Timestamps come in several formats in the same file once services are mixed. Log rotation can split one event across two files. Trace IDs may be hex, UUIDs or base64 depending on the tracer. ANSI colour codes end up in files when a TTY is detected wrongly. Time zones are often implied rather than written.

## Example report

```
mubiq: line 1: fix - multi-line stack traces break line-oriented tools
mubiq: line 2: ok - timestamps come in several formats in the same file once ser
mubiq: line 3: warn - log rotation can split one event across two files
mubiq: line 4: warn - trace IDs may be hex, UUIDs or base64 depending on the trace
mubiq: line 5: warn - ANSI colour codes end up in files when a TTY is detected wro
mubiq: line 6: warn - time zones are often implied rather than written
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

mubiq only handles err lint for log files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
