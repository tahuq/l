# genoh

genoh validates media types for vendor fix and reports problems in a stable, sortable format.

Vendor fix checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/l/releases) and [wiki](https://github.com/tahuq/l/wiki)

## The problem

What goes wrong in practice: browsers sniff content and may ignore a declared type unless nosniff is set; and separately, parameters like charset are part of the media type and change its meaning.

## Setup

```sh
npm install github:tahuq/l
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx genoh sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N types |

## Checks

- Application/octet-stream is the safe default for unknown binary data.
- Type and subtype are case-insensitive, parameter values may not be.
- Multipart boundaries must not appear inside any part body.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads types incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.


## Not supported

No automatic repair of broken types; they are listed instead.

## Reporting issues

Open an issue with the smallest type that shows the problem.

## Reference

Browsers sniff content and may ignore a declared type unless nosniff is set. Parameters like charset are part of the media type and change its meaning. Application/octet-stream is the safe default for unknown binary data. Type and subtype are case-insensitive, parameter values may not be. Multipart boundaries must not appear inside any part body. File extensions map to types differently across operating systems.

## Example run

```
[FIXABLE] genoh type=1 browsers sniff content and may ignore a declared type unless
[FIXABLE] genoh type=2 parameters like charset are part of the media type and chang
[OK] genoh type=3 application/octet-stream is the safe default for unknown bin
[OK] genoh type=4 type and subtype are case-insensitive, parameter values may 
[OK] genoh type=5 multipart boundaries must not appear inside any part body
[WARN] genoh type=6 file extensions map to types differently across operating sy
[FIXABLE] genoh type=7 browsers sniff content and may ignore a declared type unless
[OK] genoh type=8 parameters like charset are part of the media type and chang
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
