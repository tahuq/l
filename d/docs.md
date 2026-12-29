# micab

micab exists because status map on calendar files kept going wrong in our scripts.

Status map checks for calendar files (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/l/releases) and [wiki](https://github.com/tahuq/l/wiki)

## The problem

What goes wrong in practice: exceptions to a recurrence are stored as separate RECURRENCE-ID events; and separately, all-day events use DATE values, not midnight date-times.

## Quick start

```sh
npx micab sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- VTIMEZONE blocks can disagree with the current IANA rules.
- Recurrence rules with time zones expand differently across DST changes.
- UID collisions make clients merge unrelated events.
- Lines longer than 75 octets must be folded.

## Setup

```sh
npm install github:tahuq/l
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N events |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Exceptions to a recurrence are stored as separate RECURRENCE-ID events. All-day events use DATE values, not midnight date-times. VTIMEZONE blocks can disagree with the current IANA rules. Recurrence rules with time zones expand differently across DST changes. UID collisions make clients merge unrelated events. Lines longer than 75 octets must be folded.

## Example run

```
[OK] micab event=1 exceptions to a recurrence are stored as separate RECURRENCE
[FIXABLE] micab event=2 all-day events use DATE values, not midnight date-times
[OK] micab event=3 VTIMEZONE blocks can disagree with the current IANA rules
[FIXABLE] micab event=4 recurrence rules with time zones expand differently across D
[WARN] micab event=5 UID collisions make clients merge unrelated events
[WARN] micab event=6 lines longer than 75 octets must be folded
[FIXABLE] micab event=7 exceptions to a recurrence are stored as separate RECURRENCE
[FIXABLE] micab event=8 all-day events use DATE values, not midnight date-times
[FIXABLE] micab event=9 VTIMEZONE blocks can disagree with the current IANA rules
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

micab only handles status map for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
