# Roadmap

This page separates what exists today from what is planned. Nothing below is promised for a date.

## Implemented (v0.1.0)

- ML-KEM-768, ML-DSA-65 and X25519 wrappers with safe parsing.
- Experimental hybrid X25519 + ML-KEM-768 combiner (HKDF-SHA-256, transcript-bound).
- Streaming `.kvy` envelope: chunked AES-256-GCM, header digest, final record, atomic file writes.
- `KKEY` key files (optional Argon2id + AES-256-GCM) and `KSIG` signature files.
- CLI with eight commands, JSON output and stable exit codes.
- C ABI (`cdylib` + `staticlib`) with `kemvyra.h`.
- Rust API across eight crates plus the facade.
- Docker profiles, Criterion benchmarks, property tests, fuzz targets.
- 81 tests, clippy/rustfmt/rustdoc clean, MSRV 1.88 verified.

## Remaining verification work

- **Complete KAT coverage**: import official NIST ACVP vectors for ML-KEM-768 and ML-DSA-65 (X25519 already has an RFC 7748 KAT).
- **Differential testing** against a second independent implementation.
- **Independent cryptographic audit** - the highest-value open item, especially for the hybrid combiner.
- **Side-channel review**: timing measurements and a formal review (current work is a preliminary inspection only).
- **Windows key-file ACL** hardening (a decision, then implementation).
- **RustCrypto major migration** planning (`aes-gcm` 0.11, `hkdf` 0.13, `sha2` 0.11, `argon2` 0.6, `getrandom` 0.4).

## Longer-term research (not implemented)

- Crypto agility: a validated algorithm registry and typed keys.
- Standardized hybrid profiles (for example X-Wing) in place of the custom combiner.
- TLS 1.3 and X.509/PKI integration as adapters to existing stacks.
- Embedded/IoT: `no_std` support, ARM targets, gateway architecture, hardware RNG and secure key storage.

The IoT and industrial path is a **future direction only**: there is no firmware, no MQTT, no ESP32/STM32 code and no industrial gateway in this project. Research documents in the repository describe the design; none of it is shipped.

## Non-goals

Quantum simulators, QPUs, Silq/Q#, web dashboards, cloud KMS/HSM, blockchain, multi-recipient envelopes, distributed KMS, microservices and database backends.
