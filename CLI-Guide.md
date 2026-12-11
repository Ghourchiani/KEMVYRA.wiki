# CLI Guide

`kemvyra` is the command-line front end. Global flags accepted by every subcommand: `--json` (one JSON object on stdout) and `-q`/`--quiet`.

```
kemvyra [--json] [-q] <command>

commands: version, keygen, encrypt, decrypt, sign, verify, inspect, benchmark
```

## version

```text
kemvyra version [--json]
```

Human output shows the version, envelope format version and algorithm implementers. JSON: `{"name":"kemvyra","version":"0.1.0","format_version":1,"profile":"release"}`.

## keygen

```text
kemvyra keygen --out <dir> [--type kem|signing] [--mode auto|pqc|hybrid]
               [--password <pw>] [--force]
```

- `--type kem` (default): writes `kem.pub`/`kem.key`; with `--mode hybrid` also `x25519.pub`/`x25519.key`; `--mode pqc` writes only the ML-KEM pair.
- `--type signing`: writes `signing.pub`/`signing.key` (ML-DSA-65).
- `--password` (or `KEMVYRA_PASSWORD`) protects secret keys with Argon2id + AES-256-GCM; without it a warning is printed.
- Existing files abort with exit 7 unless `--force`.

## encrypt

```text
kemvyra encrypt --input <file> --output <file.kvy> --kem-pub <file>
                [--x25519-pub <file>] [--mode auto|pqc|hybrid]
                [--chunk-size <bytes>] [--force]
```

- `--mode auto` picks hybrid when `--x25519-pub` is given, otherwise pqc.
- `--chunk-size`: 4096 to 16777216 bytes, default 1048576.
- Output is written to a temporary file and renamed only after the full envelope is flushed.

## decrypt

```text
kemvyra decrypt --input <file.kvy> --output <file> --kem-key <file>
                [--x25519-key <file>] [--password <pw>] [--force]
```

The header decides the mode: pqc rejects `--x25519-key`, hybrid requires it. A failed decryption leaves nothing at `--output`.

## sign

```text
kemvyra sign --input <file> --output <file.sig> --signing-key <file>
             [--password <pw>] [--force]
```

Produces a `KSIG` container (magic, version, algorithm, signature, SHA-256 digest).

## verify

```text
kemvyra verify --input <file> --signature <file.sig> --signing-pub <file>
```

Valid: exit 0 and `signature valid`. Invalid: `signature INVALID` and exit 1. Malformed file: normal error path, exit 4.

## inspect

```text
kemvyra inspect --input <file>
```

Sniffs the magic: `KVY1` = envelope, `KKEY` = key file. Only the header is read; nothing is decrypted or authenticated.

## benchmark

```text
kemvyra benchmark [--large] [--json]
```

In-process wall-clock microbenchmarks (not Criterion). `--large` adds the 100 MiB envelope case. Criterion benches are the authoritative source.

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | success |
| 1 | generic/internal error; `verify` also uses 1 for an invalid signature |
| 3 | authentication failed |
| 4 | invalid format/key/ciphertext/version/algorithm |
| 5 | I/O error |
| 6 | key-protection failure |
| 7 | destination already exists |

## Environment

| Variable | Meaning |
|----------|---------|
| `KEMVYRA_PASSWORD` | Password for protected key files (`--password` overrides) |
| `RUST_BACKTRACE` | Standard Rust panic backtrace control |

## Complete example

```powershell
$env:KEMVYRA_PASSWORD = "correct horse battery staple"
kemvyra keygen --out keys --mode hybrid
kemvyra keygen --out keys --type signing
kemvyra encrypt --input report.pdf --output report.kvy --kem-pub keys/kem.pub --x25519-pub keys/x25519.pub --json
kemvyra decrypt --input report.kvy --output report.out.pdf --kem-key keys/kem.key --x25519-key keys/x25519.key
kemvyra sign --input report.pdf --output report.sig --signing-key keys/signing.key
kemvyra verify --input report.pdf --signature report.sig --signing-pub keys/signing.pub
kemvyra inspect --input report.kvy
```
