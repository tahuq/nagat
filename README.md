# nagat

A tiny TypeScript checker: xxe guard for XML documents, readable in one sitting.

Xxe guard checks for XML documents (typescript, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## The problem

Edge cases drive this project. Example one: CDATA sections and escaped text are equivalent after parsing. Example two: attribute order is not significant, so canonical form needs sorting.

## Setup

```sh
npm install github:tahuq/nagat
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx nagat sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N elements |

## Checks

- External entities can read local files if the parser resolves them (XXE).
- Namespace prefixes are arbitrary; only the URI identifies the namespace.
- Whitespace between elements may or may not be significant.
- An XML declaration's encoding must match the actual bytes.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads elements incrementally, so memory use stays low.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest element that shows the problem.

## Reference

CDATA sections and escaped text are equivalent after parsing. Attribute order is not significant, so canonical form needs sorting. External entities can read local files if the parser resolves them (XXE). Namespace prefixes are arbitrary; only the URI identifies the namespace. Whitespace between elements may or may not be significant. An XML declaration's encoding must match the actual bytes.

## Example run

```
[WARN] nagat element=1 CDATA sections and escaped text are equivalent after parsing
[FIXABLE] nagat element=2 attribute order is not significant, so canonical form needs 
[WARN] nagat element=3 external entities can read local files if the parser resolve
[OK] nagat element=4 namespace prefixes are arbitrary; only the URI identifies th
[OK] nagat element=5 whitespace between elements may or may not be significant
[WARN] nagat element=6 an XML declaration's encoding must match the actual bytes
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- No release yet.
