# cicuw

This repository holds cicuw, a dependency-free TypeScript helper that makes sort map on JSON documents predictable.

cicuw: compact json utility for sort map (typescript)


## Links

- [Releases](https://github.com/fehoz/roqib/releases) and [wiki](https://github.com/fehoz/roqib/wiki)

## Install

```sh
npm install github:fehoz/roqib
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx cicuw input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Why

The tool exists because NaN and Infinity are not valid JSON even though JavaScript can print them. A related trap is that integers above 2^53 lose precision when parsed as IEEE-754 doubles.

## Edge cases it handles

- Key order is not significant, so canonical output needs an explicit sort.
- A UTF-8 byte order mark before the first brace breaks many strict parsers.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.
- Deeply nested arrays can exhaust a recursive parser's stack.

## FAQ

**Does it change my JSON documents?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Small pull requests with a test case are welcome.

## Background

NaN and Infinity are not valid JSON even though JavaScript can print them. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Key order is not significant, so canonical output needs an explicit sort. A UTF-8 byte order mark before the first brace breaks many strict parsers. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Deeply nested arrays can exhaust a recursive parser's stack.

## Example report

```
cicuw: document 1: fix - NaN and Infinity are not valid JSON even though JavaScript c
cicuw: document 2: ok - integers above 2^53 lose precision when parsed as IEEE-754 d
cicuw: document 3: ok - key order is not significant, so canonical output needs an e
cicuw: document 4: warn - a UTF-8 byte order mark before the first brace breaks many s
cicuw: document 5: fix - duplicate object keys are legal per RFC 8259 but most parser
cicuw: document 6: warn - deeply nested arrays can exhaust a recursive parser's stack
cicuw: document 7: ok - NaN and Infinity are not valid JSON even though JavaScript c
cicuw: document 8: fix - integers above 2^53 lose precision when parsed as IEEE-754 d
cicuw: document 9: fix - key order is not significant, so canonical output needs an e
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
