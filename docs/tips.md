# qexib

Lint-style nbf summary checks for JSON Web Tokens, implemented in Python with zero dependencies.

Nbf summary checks for JSON Web Tokens (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/l/releases) and [wiki](https://github.com/tahuq/l/wiki)

## The problem

Alg none must be rejected, or anyone can forge a token. That alone justifies a check. Add the fact that base64url drops padding, so standard base64 decoders may fail.

## Setup

```sh
pip install git+https://github.com/tahuq/l
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m qexib sample.jwt
```

From code:

```python
from main import run

code = run(["--json", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N tokens |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |

## Checks

- Exp, nbf and iat are seconds since the epoch, not milliseconds.
- The payload is only encoded, not encrypted, unless it is a JWE.
- HS256 and RS256 confusion lets a public key be used as an HMAC secret.
- Clock skew between issuer and verifier needs a small leeway.

## Common questions

**Does it touch the original JSON Web Tokens?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads tokens incrementally, so memory use stays low.


## Not supported

No automatic repair of broken tokens; they are listed instead.

## Reporting issues

Open an issue with the smallest token that shows the problem.

## Reference

Alg none must be rejected, or anyone can forge a token. Base64url drops padding, so standard base64 decoders may fail. Exp, nbf and iat are seconds since the epoch, not milliseconds. The payload is only encoded, not encrypted, unless it is a JWE. HS256 and RS256 confusion lets a public key be used as an HMAC secret. Clock skew between issuer and verifier needs a small leeway.

## Example run

```
[FIXABLE] qexib token=1 alg none must be rejected, or anyone can forge a token
[OK] qexib token=2 base64url drops padding, so standard base64 decoders may fai
[OK] qexib token=3 exp, nbf and iat are seconds since the epoch, not millisecon
[WARN] qexib token=4 the payload is only encoded, not encrypted, unless it is a J
[OK] qexib token=5 HS256 and RS256 confusion lets a public key be used as an HM
[WARN] qexib token=6 clock skew between issuer and verifier needs a small leeway
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
