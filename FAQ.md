# FAQ

## What is KEMVYRA?

A Rust-native post-quantum cryptography toolkit: ML-KEM-768, ML-DSA-65, X25519, an experimental hybrid key exchange, streaming `.kvy` file encryption, key files, a CLI, a Rust API and a C ABI. It composes vetted implementations - it does not invent primitives.

## Is it production-ready?

No. It is experimental, not independently audited, and the hybrid construction is unreviewed. Use it for experiments, research and integration work - not as the sole protection of production-critical data.

## Is it really quantum-proof?

No such claim is made. Post-quantum algorithms are designed to resist quantum attacks, but "resistant to known attacks" is not "unbreakable", and implementation, side-channel or protocol bugs can still break a system. The project makes no claim of complete quantum security.

## What roles do ML-KEM and ML-DSA play?

- **ML-KEM-768** (FIPS 203) establishes shared secrets: it is used for `.kvy` envelope key establishment and the post-quantum half of the hybrid exchange.
- **ML-DSA-65** (FIPS 204) signs data: files and `KSIG` detached signatures.

## What is the hybrid construction?

It combines X25519 (classical) and ML-KEM-768 (post-quantum) into one key with HKDF-SHA-256, binding both ciphertexts and both public keys into the derivation. An attacker must break both algorithms. It is KEMVYRA-defined and **experimental** - not a standardized hybrid KEM - and it needs external review.

## Is it FIPS validated?

No. It uses FIPS-standardized algorithms, but there is no CMVP certificate and no validation claim.

## Is it suitable for industrial use?

Not yet. The industrial/IoT path is a documented future direction only; there is no firmware or industrial runtime. For industrial deployments today, use it only as an experimental component inside a reviewed system.

## How do I build and test it?

```bash
git clone https://github.com/Ghourchiani/KEMVYRA.git
cd KEMVYRA
cargo build --release
cargo test --workspace
```

Requires Rust 1.88 or newer. See [Getting-Started](Getting-Started).

## How do I use the CLI and the FFI?

- CLI: `kemvyra --help`; full reference in [CLI-Guide](CLI-Guide).
- FFI: build `kemvyra-ffi`, include `kemvyra.h`, link the shared/static library and free every output with `kemvyra_free_buffer`. See [FFI-Guide](FFI-Guide).

## How can I contribute?

Open an issue for a bug or design discussion, or a pull request with tests and documentation. Review, test vectors and cryptographic analysis are especially welcome. Never report a security vulnerability publicly - see `SECURITY.md`. Details in `CONTRIBUTING.md`.

## Where are the formats documented?

[File-Formats](File-Formats) summarizes `.kvy`, `KKEY` and `KSIG`; the repository has the full specifications under `docs/`.
