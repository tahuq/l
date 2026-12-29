# lugex

Use lugex when you want jti diff on JSON Web Tokens to fail loudly in CI instead of quietly in production.

Jti diff checks for JSON Web Tokens (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/l/releases) and [wiki](https://github.com/tahuq/l/wiki)

## The problem

Edge cases drive this project. Example one: base64url drops padding, so standard base64 decoders may fail. Example two: exp, nbf and iat are seconds since the epoch, not milliseconds.

## Setup

```sh
pip install git+https://github.com/tahuq/l
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m lugex sample.jwt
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
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |

## Checks

- HS256 and RS256 confusion lets a public key be used as an HMAC secret.
- The payload is only encoded, not encrypted, unless it is a JWE.
- Clock skew between issuer and verifier needs a small leeway.
- Alg none must be rejected, or anyone can forge a token.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads tokens incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Base64url drops padding, so standard base64 decoders may fail. Exp, nbf and iat are seconds since the epoch, not milliseconds. HS256 and RS256 confusion lets a public key be used as an HMAC secret. The payload is only encoded, not encrypted, unless it is a JWE. Clock skew between issuer and verifier needs a small leeway. Alg none must be rejected, or anyone can forge a token.

## Example run

```
[OK] lugex token=1 base64url drops padding, so standard base64 decoders may fai
[WARN] lugex token=2 exp, nbf and iat are seconds since the epoch, not millisecon
[FIXABLE] lugex token=3 HS256 and RS256 confusion lets a public key be used as an HM
[FIXABLE] lugex token=4 the payload is only encoded, not encrypted, unless it is a J
[FIXABLE] lugex token=5 clock skew between issuer and verifier needs a small leeway
[FIXABLE] lugex token=6 alg none must be rejected, or anyone can forge a token
[WARN] lugex token=7 base64url drops padding, so standard base64 decoders may fai
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
