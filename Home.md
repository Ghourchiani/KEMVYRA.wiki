# KEMVYRA

**A Rust-native Post-Quantum Cryptography Toolkit** - preparing classical software for the post-quantum transition.

> **Experimental software.** KEMVYRA v0.1.0 has not undergone a complete independent cryptographic security audit. Do not rely on it as the sole protection for production-critical or highly sensitive data.

## What KEMVYRA is

KEMVYRA packages the practical post-quantum cryptography stack into one small Rust workspace:

- **ML-KEM-768** key encapsulation (NIST FIPS 203)
- **ML-DSA-65** signatures (NIST FIPS 204), with detached `KSIG` signature files
- **X25519** key agreement (RFC 7748)
- **Hybrid X25519 + ML-KEM-768** key establishment with HKDF-SHA-256 (KEMVYRA-defined, experimental)
- **AES-256-GCM** streaming file encryption in a versioned `.kvy` envelope
- **`KKEY`** key files with optional Argon2id password protection
- A **Rust API** (eight crates), a **CLI** and a **C ABI**

It is **not** a quantum computer simulator, a quantum programming framework, or a quantum-resistant Bitcoin implementation. It is classical cryptography for the post-quantum transition.

## Scope

- Post-quantum KEM, signatures and hybrid key exchange.
- Authenticated file encryption with a documented binary format.
- A frozen v1 C ABI for non-Rust callers.
- Honest documentation of limitations.

Out of scope for v1: TLS/PKI stacks, firmware, MQTT, IoT runtimes, HSMs, multi-recipient envelopes, quantum-computing tooling.

## Status

- Version 0.1.0 (pre-1.0), development of v1 complete and frozen.
- Ready for packaging and external security review - **not** production-ready.
- No FIPS validation is claimed.

## Where to go next

- [README](https://github.com/Ghourchiani/KEMVYRA#readme) - overview, quick start and examples.
- [Getting-Started](Getting-Started) - build and run it yourself.
- [Architecture](Architecture) - the eight crates and how they fit.
- [Cryptographic-Algorithms](Cryptographic-Algorithms) - what each algorithm does.
- [CLI-Guide](CLI-Guide) and [FFI-Guide](FFI-Guide) - using the binary and the C ABI.
- [File-Formats](File-Formats) - `.kvy`, `KKEY`, `KSIG`.
- [Security-and-Limitations](Security-and-Limitations) - read this before trusting it.
- [Roadmap](Roadmap) and [FAQ](FAQ).
- [Release v0.1.0](https://github.com/Ghourchiani/KEMVYRA/releases/tag/v0.1.0)

---

**Author and maintainer:** [Pouya Ghourchiani](https://ghourchiani.ir/) - [GitHub](https://github.com/Ghourchiani)
