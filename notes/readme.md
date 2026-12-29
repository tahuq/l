# jucor

jucor exists because gps watch on image metadata kept going wrong in our scripts.

Gps watch checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/l/releases) and [wiki](https://github.com/tahuq/l/wiki)

## Quick start

```sh
python -m jucor sample.exif
```

From code:

```python
from main import run

code = run(["--stop", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: resizing tools often drop metadata silently. Example two: metadata can leak location and device details when images are shared.

## Setup

```sh
pip install git+https://github.com/tahuq/l
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- EXIF orientation means stored pixels may be rotated relative to display.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- EXIF date-times have no time zone unless the offset tags are present.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Large inputs?**
It reads tags incrementally, so memory use stays low.

**Does it touch the original image metadata?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Open an issue with the smallest tag that shows the problem.

## Reference

Resizing tools often drop metadata silently. Metadata can leak location and device details when images are shared. EXIF orientation means stored pixels may be rotated relative to display. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. EXIF date-times have no time zone unless the offset tags are present. XMP and IPTC can hold conflicting values for the same field.

## Example run

```
[OK] jucor tag=1 resizing tools often drop metadata silently
[WARN] jucor tag=2 metadata can leak location and device details when images ar
[WARN] jucor tag=3 EXIF orientation means stored pixels may be rotated relative
[FIXABLE] jucor tag=4 GPS coordinates in EXIF are rationals in degrees, minutes an
[FIXABLE] jucor tag=5 EXIF date-times have no time zone unless the offset tags are
[OK] jucor tag=6 XMP and IPTC can hold conflicting values for the same field
[FIXABLE] jucor tag=7 resizing tools often drop metadata silently
[OK] jucor tag=8 metadata can leak location and device details when images ar
[FIXABLE] jucor tag=9 EXIF orientation means stored pixels may be rotated relative
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
