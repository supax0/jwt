<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# jwt

**Sign and verify JSON Web Tokens**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

JSON Web Tokens (RFC 7519) signed as JWS (RFC 7515), and JSON Web Keys (RFC 7517).

## Features

- Signing and verifying with HS256/384/512, RS256/384/512, PS256/384/512, ES256/384 and EdDSA
- Checks of the issuer, subject, audience, times and type of token
- Keys from PEM, PKCS#8, JWK and JWK sets
- The receiver, not the token, says which algorithms are accepted; tokens without a signature are always refused
- Each algorithm takes its own kind of key, and keys have minimum lengths

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add jwt
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `jwt.token` | `رمز_جسون_للويب.رمز` | Issuing and reading tokens |
| `jwt.claims` | `رمز_جسون_للويب.مطالبات` | The claims of a token |
| `jwt.validation` | `رمز_جسون_للويب.تحقق` | What is asked of a token |
| `jwt.key` | `رمز_جسون_للويب.مفتاح` | Keys and reading them |
| `jwt.jwk` | `رمز_جسون_للويب.مفتاح_جي_دبليو_كي` | JSON Web Keys |
| `jwt.jws` | `رمز_جسون_للويب.توقيع_جي_دبليو_إس` | Signing any data |
| `jwt.algorithm` | `رمز_جسون_للويب.خوارزمية` | Algorithms |
| `jwt.error` | `رمز_جسون_للويب.أخطاء` | Errors |

## Notes

- Tokens are signed, not encrypted: everyone who sees one can read it.
- ES512 and ES256K are not available.
- Keys and addresses that a token itself carries (jwk, jku, x5c) are ignored.

## License

[MIT](../../LICENSE)
