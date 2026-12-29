# tobiz

Use tobiz when you want drive trace on file paths to fail loudly in CI instead of quietly in production.

Drive trace checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/l/releases) and [wiki](https://github.com/tahuq/l/wiki)

## The problem

What goes wrong in practice: symlinks can make two different paths point to one file; and separately, Windows accepts both slashes but some APIs only one.

## Quick start

```sh
python -m tobiz sample.path
```

From code:

```python
from main import run

code = run(["--apply", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Path length limits differ between systems and APIs.
- Reserved names like CON and NUL cannot be files on Windows.
- Unicode file names may be stored in NFC or NFD depending on the OS.

## Setup

```sh
pip install git+https://github.com/tahuq/l
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N paths |

## Not supported

No automatic repair of broken paths; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Symlinks can make two different paths point to one file. Windows accepts both slashes but some APIs only one. Path length limits differ between systems and APIs. Reserved names like CON and NUL cannot be files on Windows. Unicode file names may be stored in NFC or NFD depending on the OS. Case-insensitive file systems make Readme.md and README.md collide.

## Example run

```
[OK] tobiz path=1 symlinks can make two different paths point to one file
[OK] tobiz path=2 Windows accepts both slashes but some APIs only one
[FIXABLE] tobiz path=3 path length limits differ between systems and APIs
[OK] tobiz path=4 reserved names like CON and NUL cannot be files on Windows
[OK] tobiz path=5 Unicode file names may be stored in NFC or NFD depending on 
[WARN] tobiz path=6 case-insensitive file systems make Readme.md and README.md c
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

tobiz only handles drive trace for file paths. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest path that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
