# nureb

nureb checks CSV files for dup audit problems and prints a short, stable report you can diff in CI.

nureb: compact csv utility for dup audit (python)


## Links

- [Releases](https://github.com/fehoz/roqib/releases) and [wiki](https://github.com/fehoz/roqib/wiki)

## Why

The tool exists because Excel adds a BOM and may use semicolons in some locales. A related trap is that header names often differ only in case, spaces or punctuation.

## Install

```sh
pip install git+https://github.com/fehoz/roqib
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m nureb input.csv
```

Or from code:

```python
from main import run

status = run(["--fix", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N rows |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- Numeric-looking IDs lose leading zeros when opened in spreadsheets.
- Empty trailing columns change the field count per row.
- Mixed line endings appear when files are concatenated.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams rows where the format allows, so memory stays roughly flat.

**Does it change my CSV files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Excel adds a BOM and may use semicolons in some locales. Header names often differ only in case, spaces or punctuation. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Empty trailing columns change the field count per row. Mixed line endings appear when files are concatenated. RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Example report

```
nureb: row 1: warn - Excel adds a BOM and may use semicolons in some locales
nureb: row 2: fix - header names often differ only in case, spaces or punctuatio
nureb: row 3: fix - numeric-looking IDs lose leading zeros when opened in spread
nureb: row 4: fix - empty trailing columns change the field count per row
nureb: row 5: fix - mixed line endings appear when files are concatenated
nureb: row 6: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
nureb: row 7: warn - Excel adds a BOM and may use semicolons in some locales
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
