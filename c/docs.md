# kofap

Use kofap when you want font fix on media types to fail loudly in CI instead of quietly in production.

Font fix checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/l/releases) and [wiki](https://github.com/tahuq/l/wiki)

## The problem

Edge cases drive this project. Example one: multipart boundaries must not appear inside any part body. Example two: file extensions map to types differently across operating systems.

## Setup

```sh
npm install github:tahuq/l
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx kofap sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N types |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |

## Checks

- Parameters like charset are part of the media type and change its meaning.
- Type and subtype are case-insensitive, parameter values may not be.
- Application/octet-stream is the safe default for unknown binary data.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original media types?**
Never. Fixes, if requested, go to a new file.


## Not supported

No automatic repair of broken types; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Multipart boundaries must not appear inside any part body. File extensions map to types differently across operating systems. Parameters like charset are part of the media type and change its meaning. Type and subtype are case-insensitive, parameter values may not be. Application/octet-stream is the safe default for unknown binary data. Browsers sniff content and may ignore a declared type unless nosniff is set.

## Example run

```
[WARN] kofap type=1 multipart boundaries must not appear inside any part body
[OK] kofap type=2 file extensions map to types differently across operating sy
[OK] kofap type=3 parameters like charset are part of the media type and chang
[OK] kofap type=4 type and subtype are case-insensitive, parameter values may 
[OK] kofap type=5 application/octet-stream is the safe default for unknown bin
[FIXABLE] kofap type=6 browsers sniff content and may ignore a declared type unless
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

kofap only handles font fix for media types. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
