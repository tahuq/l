# rixiz

rixiz exists because date summary on image metadata kept going wrong in our scripts.

Date summary checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/l/releases) and [wiki](https://github.com/tahuq/l/wiki)

## The problem

Edge cases drive this project. Example one: GPS coordinates in EXIF are rationals in degrees, minutes and seconds. Example two: EXIF date-times have no time zone unless the offset tags are present.

## Quick start

```sh
python -m rixiz sample.exif
```

From code:

```python
from main import run

code = run(["--stop", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Resizing tools often drop metadata silently.
- Metadata can leak location and device details when images are shared.
- EXIF orientation means stored pixels may be rotated relative to display.

## Setup

```sh
pip install git+https://github.com/tahuq/l
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

GPS coordinates in EXIF are rationals in degrees, minutes and seconds. EXIF date-times have no time zone unless the offset tags are present. Resizing tools often drop metadata silently. Metadata can leak location and device details when images are shared. EXIF orientation means stored pixels may be rotated relative to display. XMP and IPTC can hold conflicting values for the same field.

## Example run

```
[OK] rixiz tag=1 GPS coordinates in EXIF are rationals in degrees, minutes an
[WARN] rixiz tag=2 EXIF date-times have no time zone unless the offset tags are
[OK] rixiz tag=3 resizing tools often drop metadata silently
[FIXABLE] rixiz tag=4 metadata can leak location and device details when images ar
[WARN] rixiz tag=5 EXIF orientation means stored pixels may be rotated relative
[FIXABLE] rixiz tag=6 XMP and IPTC can hold conflicting values for the same field
[FIXABLE] rixiz tag=7 GPS coordinates in EXIF are rationals in degrees, minutes an
[WARN] rixiz tag=8 EXIF date-times have no time zone unless the offset tags are
[FIXABLE] rixiz tag=9 resizing tools often drop metadata silently
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

rixiz only handles date summary for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
