# wifap

A tiny Python checker: iat audit for JSON Web Tokens, readable in one sitting.

Iat audit checks for JSON Web Tokens (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about iat audit
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/wifap/releases) and [wiki](https://github.com/tahuq/wifap/wiki)

## The problem

HS256 and RS256 confusion lets a public key be used as an HMAC secret. That alone justifies a check. Add the fact that clock skew between issuer and verifier needs a small leeway.

## Setup

```sh
pip install git+https://github.com/tahuq/wifap
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m wifap sample.jwt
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
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N tokens |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |

## Checks

- Alg none must be rejected, or anyone can forge a token.
- The payload is only encoded, not encrypted, unless it is a JWE.
- Exp, nbf and iat are seconds since the epoch, not milliseconds.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original JSON Web Tokens?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.


## Not supported

No automatic repair of broken tokens; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

HS256 and RS256 confusion lets a public key be used as an HMAC secret. Clock skew between issuer and verifier needs a small leeway. Alg none must be rejected, or anyone can forge a token. The payload is only encoded, not encrypted, unless it is a JWE. Exp, nbf and iat are seconds since the epoch, not milliseconds. Base64url drops padding, so standard base64 decoders may fail.

## Example run

```
[OK] wifap token=1 HS256 and RS256 confusion lets a public key be used as an HM
[FIXABLE] wifap token=2 clock skew between issuer and verifier needs a small leeway
[WARN] wifap token=3 alg none must be rejected, or anyone can forge a token
[WARN] wifap token=4 the payload is only encoded, not encrypted, unless it is a J
[FIXABLE] wifap token=5 exp, nbf and iat are seconds since the epoch, not millisecon
[WARN] wifap token=6 base64url drops padding, so standard base64 decoders may fai
[OK] wifap token=7 HS256 and RS256 confusion lets a public key be used as an HM
[WARN] wifap token=8 clock skew between issuer and verifier needs a small leeway
[FIXABLE] wifap token=9 alg none must be rejected, or anyone can forge a token
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
