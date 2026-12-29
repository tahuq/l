# mitov

A tiny Python checker: dotdot report for file paths, readable in one sitting.

Dotdot report checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/l/releases) and [wiki](https://github.com/tahuq/l/wiki)

## Quick start

```sh
python -m mitov sample.path
```

From code:

```python
from main import run

code = run(["--apply", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Unicode file names may be stored in NFC or NFD depending on the OS. That alone justifies a check. Add the fact that path length limits differ between systems and APIs.

## Setup

```sh
pip install git+https://github.com/tahuq/l
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Symlinks can make two different paths point to one file.
- Case-insensitive file systems make Readme.md and README.md collide.
- Reserved names like CON and NUL cannot be files on Windows.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N paths |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |

## Not supported

No automatic repair of broken paths; they are listed instead.

## Common questions

**Large inputs?**
It reads paths incrementally, so memory use stays low.

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Open an issue with the smallest path that shows the problem.

## Reference

Unicode file names may be stored in NFC or NFD depending on the OS. Path length limits differ between systems and APIs. Symlinks can make two different paths point to one file. Case-insensitive file systems make Readme.md and README.md collide. Reserved names like CON and NUL cannot be files on Windows. Windows accepts both slashes but some APIs only one.

## Example run

```
[WARN] mitov path=1 Unicode file names may be stored in NFC or NFD depending on 
[OK] mitov path=2 path length limits differ between systems and APIs
[OK] mitov path=3 symlinks can make two different paths point to one file
[WARN] mitov path=4 case-insensitive file systems make Readme.md and README.md c
[WARN] mitov path=5 reserved names like CON and NUL cannot be files on Windows
[FIXABLE] mitov path=6 Windows accepts both slashes but some APIs only one
[WARN] mitov path=7 Unicode file names may be stored in NFC or NFD depending on 
[OK] mitov path=8 path length limits differ between systems and APIs
[OK] mitov path=9 symlinks can make two different paths point to one file
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

mitov only handles dotdot report for file paths. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
