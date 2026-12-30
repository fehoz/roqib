# ledug

ledug is a small TypeScript tool for unused count on environment files: it reads input, reports what it finds, and exits with a clear status code.

ledug: compact env utility for unused count (typescript)


## Links

- [Releases](https://github.com/fehoz/roqib/releases) and [wiki](https://github.com/fehoz/roqib/wiki)

## Install

```sh
npm install github:fehoz/roqib
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx ledug input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N variables |

## Why

The tool exists because duplicate keys silently override earlier ones. A related trap is that .env files have no single standard for quoting or escaping.

## Edge cases it handles

- Export prefixes are accepted by some loaders and not others.
- Multi-line values need quotes and are often mishandled.
- Secrets end up in .env files that get committed.
- Variable expansion like ${VAR} is loader-specific.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Small pull requests with a test case are welcome.

## Background

Duplicate keys silently override earlier ones. .env files have no single standard for quoting or escaping. Export prefixes are accepted by some loaders and not others. Multi-line values need quotes and are often mishandled. Secrets end up in .env files that get committed. Variable expansion like ${VAR} is loader-specific.

## Example report

```
ledug: variable 1: warn - duplicate keys silently override earlier ones
ledug: variable 2: warn - .env files have no single standard for quoting or escaping
ledug: variable 3: fix - export prefixes are accepted by some loaders and not others
ledug: variable 4: warn - multi-line values need quotes and are often mishandled
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
