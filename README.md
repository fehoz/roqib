# gadov

gadov is a small TypeScript tool for pointer diff on JSON documents: it reads input, reports what it finds, and exits with a clear status code.

gadov: compact json utility for pointer diff (typescript)


## Links

- [Releases](https://github.com/fehoz/roqib/releases) and [wiki](https://github.com/fehoz/roqib/wiki)

## Install

```sh
npm install github:fehoz/roqib
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx gadov input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N documents |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

Two details cause most bugs here. First, deeply nested arrays can exhaust a recursive parser's stack. Second, integers above 2^53 lose precision when parsed as IEEE-754 doubles.

## Edge cases it handles

- A UTF-8 byte order mark before the first brace breaks many strict parsers.
- Key order is not significant, so canonical output needs an explicit sort.
- NaN and Infinity are not valid JSON even though JavaScript can print them.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Deeply nested arrays can exhaust a recursive parser's stack. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. A UTF-8 byte order mark before the first brace breaks many strict parsers. Key order is not significant, so canonical output needs an explicit sort. NaN and Infinity are not valid JSON even though JavaScript can print them. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## Example report

```
gadov: document 1: fix - deeply nested arrays can exhaust a recursive parser's stack
gadov: document 2: fix - integers above 2^53 lose precision when parsed as IEEE-754 d
gadov: document 3: ok - a UTF-8 byte order mark before the first brace breaks many s
gadov: document 4: ok - key order is not significant, so canonical output needs an e
gadov: document 5: ok - NaN and Infinity are not valid JSON even though JavaScript c
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
