# kunim

kunim validates INI and config files for sec map and reports problems in a stable, sortable format.

Sec map checks for INI and config files (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/l/releases) and [wiki](https://github.com/tahuq/l/wiki)

## The problem

What goes wrong in practice: keys outside any section are accepted by some parsers and rejected by others; and separately, there is no INI standard; every parser picks its own comment and escape rules.

## Quick start

```sh
python -m kunim sample.ini
```

From code:

```python
from main import run

code = run(["--apply", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Line continuation with leading whitespace is a Python configparser feature.
- Inline comments after a value are part of the value for some parsers.
- Repeated keys either override, append or raise, depending on the library.

## Setup

```sh
pip install git+https://github.com/tahuq/l
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Keys outside any section are accepted by some parsers and rejected by others. There is no INI standard; every parser picks its own comment and escape rules. Line continuation with leading whitespace is a Python configparser feature. Inline comments after a value are part of the value for some parsers. Repeated keys either override, append or raise, depending on the library. Section names may or may not be case-sensitive.

## Example run

```
[FIXABLE] kunim setting=1 keys outside any section are accepted by some parsers and re
[WARN] kunim setting=2 there is no INI standard; every parser picks its own comment
[OK] kunim setting=3 line continuation with leading whitespace is a Python config
[OK] kunim setting=4 inline comments after a value are part of the value for some
[FIXABLE] kunim setting=5 repeated keys either override, append or raise, depending on
[WARN] kunim setting=6 section names may or may not be case-sensitive
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

kunim only handles sec map for INI and config files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
