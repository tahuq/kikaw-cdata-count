# kikaw-cdata-count

A tiny TypeScript checker: cdata count for XML documents, readable in one sitting.

Cdata count checks for XML documents (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about cdata count
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/kikaw-cdata-count/releases) and [wiki](https://github.com/tahuq/kikaw-cdata-count/wiki)

## Quick start

```sh
npx kikaw-cdata-count sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: an XML declaration's encoding must match the actual bytes; and separately, whitespace between elements may or may not be significant.

## Setup

```sh
npm install github:tahuq/kikaw-cdata-count
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Namespace prefixes are arbitrary; only the URI identifies the namespace.
- External entities can read local files if the parser resolves them (XXE).
- CDATA sections and escaped text are equivalent after parsing.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N elements |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Large inputs?**
It reads elements incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Open an issue with the smallest element that shows the problem.

## Reference

An XML declaration's encoding must match the actual bytes. Whitespace between elements may or may not be significant. Namespace prefixes are arbitrary; only the URI identifies the namespace. External entities can read local files if the parser resolves them (XXE). CDATA sections and escaped text are equivalent after parsing. Attribute order is not significant, so canonical form needs sorting.

## Example run

```
[FIXABLE] kikaw-cdata-count element=1 an XML declaration's encoding must match the actual bytes
[WARN] kikaw-cdata-count element=2 whitespace between elements may or may not be significant
[OK] kikaw-cdata-count element=3 namespace prefixes are arbitrary; only the URI identifies th
[FIXABLE] kikaw-cdata-count element=4 external entities can read local files if the parser resolve
[WARN] kikaw-cdata-count element=5 CDATA sections and escaped text are equivalent after parsing
[FIXABLE] kikaw-cdata-count element=6 attribute order is not significant, so canonical form needs 
[WARN] kikaw-cdata-count element=7 an XML declaration's encoding must match the actual bytes
[WARN] kikaw-cdata-count element=8 whitespace between elements may or may not be significant
[OK] kikaw-cdata-count element=9 namespace prefixes are arbitrary; only the URI identifies th
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
