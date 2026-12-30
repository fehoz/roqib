# welac

welac grew out of a script I kept copying between projects to handle etag trace in checksums and digests.

welac: compact hash utility for etag trace (typescript)


## Links

- [Releases](https://github.com/fehoz/roqib/releases) and [wiki](https://github.com/fehoz/roqib/wiki)

## Usage

```sh
npx welac input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: hex digests may be upper or lower case for the same value, and base64 and base64url encodings differ in two characters and padding.

## Install

```sh
npm install github:fehoz/roqib
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- SRI strings prefix the algorithm name, which plain digests lack.
- Truncated digests are common in UIs but weaker.
- The same file hashed in text mode on Windows can differ.
- Line-ending conversion changes the hash of a text file.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N digests |

## Limitations

It does not try to repair every malformed digest; it reports what it cannot handle.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Hex digests may be upper or lower case for the same value. Base64 and base64url encodings differ in two characters and padding. SRI strings prefix the algorithm name, which plain digests lack. Truncated digests are common in UIs but weaker. The same file hashed in text mode on Windows can differ. Line-ending conversion changes the hash of a text file.

## Example report

```
welac: digest 1: fix - hex digests may be upper or lower case for the same value
welac: digest 2: warn - base64 and base64url encodings differ in two characters and 
welac: digest 3: warn - SRI strings prefix the algorithm name, which plain digests l
welac: digest 4: ok - truncated digests are common in UIs but weaker
welac: digest 5: ok - the same file hashed in text mode on Windows can differ
welac: digest 6: ok - line-ending conversion changes the hash of a text file
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
