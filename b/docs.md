# tiwog

Use tiwog when you want currency trace on locale identifiers to fail loudly in CI instead of quietly in production.

Currency trace checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/l/releases) and [wiki](https://github.com/tahuq/l/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/l
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m tiwog sample.locale
```

From code:

```python
from main import run

code = run(["--apply", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N locales |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |

## The problem

Edge cases drive this project. Example one: plural rules vary: some languages have six plural forms. Example two: sorting order depends on locale, not on code point order.

## Checks

- Number formatting swaps comma and period between locales.
- Fallback chains decide what a user sees when a translation is missing.
- BCP 47 tags use hyphens while POSIX locales use underscores.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads locales incrementally, so memory use stays low.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Plural rules vary: some languages have six plural forms. Sorting order depends on locale, not on code point order. Number formatting swaps comma and period between locales. Fallback chains decide what a user sees when a translation is missing. BCP 47 tags use hyphens while POSIX locales use underscores. Script subtags like zh-Hant matter more than region for Chinese.

## Example run

```
[WARN] tiwog locale=1 plural rules vary: some languages have six plural forms
[WARN] tiwog locale=2 sorting order depends on locale, not on code point order
[OK] tiwog locale=3 number formatting swaps comma and period between locales
[FIXABLE] tiwog locale=4 fallback chains decide what a user sees when a translation i
[OK] tiwog locale=5 BCP 47 tags use hyphens while POSIX locales use underscores
[FIXABLE] tiwog locale=6 script subtags like zh-Hant matter more than region for Chin
[OK] tiwog locale=7 plural rules vary: some languages have six plural forms
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

tiwog only handles currency trace for locale identifiers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
