# vusuz

A tiny Python checker: bool sort for INI and config files, readable in one sitting.

Bool sort checks for INI and config files (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/l/releases) and [wiki](https://github.com/tahuq/l/wiki)

## The problem

What goes wrong in practice: repeated keys either override, append or raise, depending on the library; and separately, section names may or may not be case-sensitive.

## Setup

```sh
pip install git+https://github.com/tahuq/l
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m vusuz sample.ini
```

From code:

```python
from main import run

code = run(["--json", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N settings |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |

## Checks

- Line continuation with leading whitespace is a Python configparser feature.
- Keys outside any section are accepted by some parsers and rejected by others.
- There is no INI standard; every parser picks its own comment and escape rules.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads settings incrementally, so memory use stays low.

**Does it touch the original INI and config files?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Repeated keys either override, append or raise, depending on the library. Section names may or may not be case-sensitive. Line continuation with leading whitespace is a Python configparser feature. Keys outside any section are accepted by some parsers and rejected by others. There is no INI standard; every parser picks its own comment and escape rules. Inline comments after a value are part of the value for some parsers.

## Example run

```
[WARN] vusuz setting=1 repeated keys either override, append or raise, depending on
[OK] vusuz setting=2 section names may or may not be case-sensitive
[WARN] vusuz setting=3 line continuation with leading whitespace is a Python config
[FIXABLE] vusuz setting=4 keys outside any section are accepted by some parsers and re
[WARN] vusuz setting=5 there is no INI standard; every parser picks its own comment
[FIXABLE] vusuz setting=6 inline comments after a value are part of the value for some
[WARN] vusuz setting=7 repeated keys either override, append or raise, depending on
[WARN] vusuz setting=8 section names may or may not be case-sensitive
[WARN] vusuz setting=9 line continuation with leading whitespace is a Python config
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
