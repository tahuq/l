# naxut

Use naxut when you want hyphen trace on UUIDs and IDs to fail loudly in CI instead of quietly in production.

Hyphen trace checks for UUIDs and IDs (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/l/releases) and [wiki](https://github.com/tahuq/l/wiki)

## Setup

```sh
npm install github:tahuq/l
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx naxut sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |

## The problem

Edge cases drive this project. Example one: UUID version 7 is time-ordered, version 4 is random. Example two: uppercase and lowercase hex forms denote the same UUID.

## Checks

- Some systems store UUIDs with braces or without hyphens.
- The nil UUID (all zeros) often slips through validation.
- ULIDs use Crockford base32 and sort lexically by time.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original UUIDs and IDs?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Open an issue with the smallest identifier that shows the problem.

## Reference

UUID version 7 is time-ordered, version 4 is random. Uppercase and lowercase hex forms denote the same UUID. Some systems store UUIDs with braces or without hyphens. The nil UUID (all zeros) often slips through validation. ULIDs use Crockford base32 and sort lexically by time. Byte order of UUIDs differs in some Microsoft formats.

## Example run

```
[FIXABLE] naxut identifier=1 UUID version 7 is time-ordered, version 4 is random
[FIXABLE] naxut identifier=2 uppercase and lowercase hex forms denote the same UUID
[FIXABLE] naxut identifier=3 some systems store UUIDs with braces or without hyphens
[WARN] naxut identifier=4 the nil UUID (all zeros) often slips through validation
[OK] naxut identifier=5 ULIDs use Crockford base32 and sort lexically by time
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

naxut only handles hyphen trace for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
