# Architecture

KEMVYRA is one Cargo workspace of eight crates, layered so each crate depends only on lower layers. No cycles.

```mermaid
graph TD
    CLI[kemvyra-cli] --> ENC[kemvyra-encryption]
    CLI --> KEM[kemvyra-kem]
    CLI --> SIG[kemvyra-signatures]
    CLI --> KS[kemvyra-keystore]
    FFI[kemvyra-ffi] --> ENC
    FFI --> KEM
    FFI --> SIG
    FACADE[kemvyra facade] --> CORE[kemvyra-core]
    FACADE --> ENC
    FACADE --> KEM
    FACADE --> SIG
    FACADE --> KS
    ENC --> KEM
    ENC --> CORE
    KEM --> CORE
    SIG --> CORE
    KS --> CORE
```

## The eight crates

| Crate | Responsibility |
|-------|----------------|
| `kemvyra-core` | Shared vocabulary: algorithm/mode/key-kind identifiers, byte sizes, `Error`/`Result`, `EnvelopeConfig`, version constants. No cryptographic implementation. |
| `kemvyra-kem` | ML-KEM-768 keygen/encapsulate/decapsulate, X25519 agreement (rejects all-zero), hybrid X25519 + ML-KEM-768 combiner. |
| `kemvyra-signatures` | ML-DSA-65 keygen/sign/verify and the `KSIG` detached signature container with file helpers. |
| `kemvyra-encryption` | AES-256-GCM and HKDF-SHA-256 helpers, the versioned `.kvy` header, chunked streaming encryption/decryption, file helpers with atomic writes. |
| `kemvyra-keystore` | `KKEY` key files: versioned binary format, optional Argon2id + AES-256-GCM protection, public-key digest check. |
| `kemvyra-ffi` | The C ABI (`cdylib` + `staticlib`): the only crate with `unsafe`, every entry point validates pointers/lengths and catches panics. |
| `kemvyra-cli` | The `kemvyra` binary: eight commands, human and JSON output, stable exit codes, safe overwrite. |
| `kemvyra` | Facade re-exporting the crates behind Cargo features; the entry point for Rust developers. |

## Feature flags (facade)

| Feature | Pulls in |
|---------|----------|
| `kem` | `kemvyra-kem` |
| `signatures` | `kemvyra-signatures` |
| `encryption` | `kemvyra-encryption` |
| `keystore` | `kemvyra-keystore` |
| `full` | all of the above |
| `default` | see `crates/kemvyra/Cargo.toml` |

`kemvyra-core` is always available; the FFI and CLI crates depend on everything they need directly.

## Data flows

**File encryption (`.kvy`):**
1. The recipient's public key(s) are validated (`RecipientPublic`).
2. A KEM encapsulation produces a shared secret (ML-KEM, or hybrid).
3. HKDF derives the FEK wrap key; AES-GCM wraps a random 32-byte FEK.
4. The plaintext streams in chunks; each chunk gets a key derived from the FEK and its index, a random nonce, and AAD binding the header digest, index, count and length.
5. A final record authenticates the chunk count and header digest; the file is renamed into place only on success.

**Signatures:** ML-DSA-65 over raw message bytes; `KSIG` wraps the signature with a digest for corruption detection.

**FFI:** Rust allocates output buffers; C frees them exactly once with `kemvyra_free_buffer`. Inputs are borrowed for the duration of the call. Errors are numeric status codes with a thread-local message.

## Design principles

- One direction of dependency; no cycles.
- Versioned, deterministic binary formats; parsers treat every byte as hostile and bound lengths before allocating.
- Secrets in zeroizing containers where practical; zeroization is best-effort.
- `unsafe` only at the C boundary, with validated pointers and panic containment.
- No custom cryptography: primitives come from RustCrypto and dalek.

See `ARCHITECTURE.md` in the repository for the detailed document.
