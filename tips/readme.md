# pesib

pesib validates JSON Web Tokens for sub watch and reports problems in a stable, sortable format.

Sub watch checks for JSON Web Tokens (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/l/releases) and [wiki](https://github.com/tahuq/l/wiki)

## The problem

The payload is only encoded, not encrypted, unless it is a JWE. That alone justifies a check. Add the fact that clock skew between issuer and verifier needs a small leeway.

## Quick start

```sh
python -m pesib sample.jwt
```

From code:

```python
from main import run

code = run(["--apply", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Alg none must be rejected, or anyone can forge a token.
- HS256 and RS256 confusion lets a public key be used as an HMAC secret.
- Base64url drops padding, so standard base64 decoders may fail.
- Exp, nbf and iat are seconds since the epoch, not milliseconds.

## Setup

```sh
pip install git+https://github.com/tahuq/l
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N tokens |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |

## Not supported

No automatic repair of broken tokens; they are listed instead.

## Reporting issues

Open an issue with the smallest token that shows the problem.

## Reference

The payload is only encoded, not encrypted, unless it is a JWE. Clock skew between issuer and verifier needs a small leeway. Alg none must be rejected, or anyone can forge a token. HS256 and RS256 confusion lets a public key be used as an HMAC secret. Base64url drops padding, so standard base64 decoders may fail. Exp, nbf and iat are seconds since the epoch, not milliseconds.

## Example run

```
[OK] pesib token=1 the payload is only encoded, not encrypted, unless it is a J
[FIXABLE] pesib token=2 clock skew between issuer and verifier needs a small leeway
[WARN] pesib token=3 alg none must be rejected, or anyone can forge a token
[OK] pesib token=4 HS256 and RS256 confusion lets a public key be used as an HM
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

pesib only handles sub watch for JSON Web Tokens. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest token that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
