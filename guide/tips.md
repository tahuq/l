# wasac

Use wasac when you want schema audit on XML documents to fail loudly in CI instead of quietly in production.

Schema audit checks for XML documents (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/l/releases) and [wiki](https://github.com/tahuq/l/wiki)

## Setup

```sh
npm install github:tahuq/l
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx wasac sample.xml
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
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |

## The problem

CDATA sections and escaped text are equivalent after parsing. That alone justifies a check. Add the fact that namespace prefixes are arbitrary; only the URI identifies the namespace.

## Checks

- External entities can read local files if the parser resolves them (XXE).
- An XML declaration's encoding must match the actual bytes.
- Whitespace between elements may or may not be significant.
- Attribute order is not significant, so canonical form needs sorting.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

CDATA sections and escaped text are equivalent after parsing. Namespace prefixes are arbitrary; only the URI identifies the namespace. External entities can read local files if the parser resolves them (XXE). An XML declaration's encoding must match the actual bytes. Whitespace between elements may or may not be significant. Attribute order is not significant, so canonical form needs sorting.

## Example run

```
[OK] wasac element=1 CDATA sections and escaped text are equivalent after parsing
[WARN] wasac element=2 namespace prefixes are arbitrary; only the URI identifies th
[WARN] wasac element=3 external entities can read local files if the parser resolve
[FIXABLE] wasac element=4 an XML declaration's encoding must match the actual bytes
[FIXABLE] wasac element=5 whitespace between elements may or may not be significant
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

wasac only handles schema audit for XML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
