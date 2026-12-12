# kagipass

> **this project is still experimental.** not intended for production use (yet)

**kagipass** (鍵 / _kagi_ = "key" in Japanese) is a deterministic password generator based on Argon2id.

kagipass creates strong, reproducible passwords from:

- a case-insensitive **service name** (e.g. `github`, `discord`)
- a case-sensitive **master password**
- an optional **pepper**

given the same inputs and version, kagipass always produces the same password.
this lets you regenerate passwords without actually storing them.

## installation

### pipx

```sh
pipx install kagipass
```

### uv

```sh
uv tool install kagipass
```

# quick start

```sh
# generate a password for a service with length 50
kagipass -S github -L 50

# force generation of a new pepper
kagipass --generate-pepper
```

on first run, kagipass will generate a high-entropy pepper.
you must save this pepper, losing it means you can no longer recreate your passwords generated with the pepper.

# security

kagipass is experimental and has not been independently audited.
the security of generated passwords really depends on:

- the strength of your master password
- keeping your master password and the pepper secret
- the correctness of the implementation
- the underlying cryptographic libraries

feel free to point out any security issues.
