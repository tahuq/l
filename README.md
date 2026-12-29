# legib

legib validates calendar files for rdate lint and reports problems in a stable, sortable format.

Rdate lint checks for calendar files (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/l/releases) and [wiki](https://github.com/tahuq/l/wiki)

## The problem

Edge cases drive this project. Example one: lines longer than 75 octets must be folded. Example two: exceptions to a recurrence are stored as separate RECURRENCE-ID events.

## Quick start

```sh
npx legib sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- UID collisions make clients merge unrelated events.
- All-day events use DATE values, not midnight date-times.
- Recurrence rules with time zones expand differently across DST changes.

## Setup

```sh
npm install github:tahuq/l
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N events |

## Not supported

No automatic repair of broken events; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Lines longer than 75 octets must be folded. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. UID collisions make clients merge unrelated events. All-day events use DATE values, not midnight date-times. Recurrence rules with time zones expand differently across DST changes. VTIMEZONE blocks can disagree with the current IANA rules.

## Example run

```
[FIXABLE] legib event=1 lines longer than 75 octets must be folded
[FIXABLE] legib event=2 exceptions to a recurrence are stored as separate RECURRENCE
[WARN] legib event=3 UID collisions make clients merge unrelated events
[OK] legib event=4 all-day events use DATE values, not midnight date-times
[FIXABLE] legib event=5 recurrence rules with time zones expand differently across D
[FIXABLE] legib event=6 VTIMEZONE blocks can disagree with the current IANA rules
[FIXABLE] legib event=7 lines longer than 75 octets must be folded
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

legib only handles rdate lint for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
