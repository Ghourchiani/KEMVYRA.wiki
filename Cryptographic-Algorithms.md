# Cryptographic Algorithms

KEMVYRA uses only standardized algorithms from vetted implementations. The hybrid combiner and the container formats are KEMVYRA-defined.

## ML-KEM-768 (FIPS 203)

Key encapsulation mechanism (KEM): a recipient's encapsulation key produces a ciphertext plus a shared secret; the decapsulation key recovers the same secret.

| Item | Bytes |
|------|-------|
| Encapsulation (public) key | 1184 |
| Decapsulation key seed | 64 |
| Ciphertext | 1088 |
| Shared secret | 32 |

- Provided by the RustCrypto `ml-kem` crate.
- Decapsulation uses **implicit rejection** for invalid ciphertexts: it returns a deterministic but unrelated secret instead of an error. Authenticity therefore comes from the AEAD that consumes the secret, never from decapsulation alone.
- Role in KEMVRA: the post-quantum half of `.kvy` envelope key establishment, and the post-quantum half of the hybrid exchange.

## ML-DSA-65 (FIPS 204)

Digital signature scheme, security category 3.

| Item | Bytes |
|------|-------|
| Verifying (public) key | 1952 |
| Signing key seed | 32 |
| Signature | 3309 |

- Provided by the RustCrypto `ml-dsa` crate.
- Signing is deterministic (the FIPS 204 permitted variant); the randomized variant is not exposed in v1.
- Role: signing files and the `KSIG` detached signature container.

## X25519 (RFC 7748)

Elliptic-curve Diffie-Hellman over Curve25519.

- Public and secret keys are 32 bytes each.
- KEMVYRA rejects an all-zero shared secret (low-order peer points), which prevents a trivial key-fixing attack.
- A non-zero result alone does not prove contributory behavior; the hybrid construction additionally binds both public keys into the KDF.
- Role: the classical half of the hybrid exchange.

## Hybrid X25519 + ML-KEM-768 (KEMVYRA-defined - experimental)

Combines the classical and post-quantum secrets so an attacker must break both. The construction (see `hybrid.rs`):

```
transcript = "KEMVYRA-hybrid-v1"
           || LP(mlkem_ciphertext) || LP(x25519_ephemeral_public)
           || LP(mlkem_public_key) || LP(x25519_public_key)
salt       = SHA-256(transcript)
ikm        = x25519_shared_secret || mlkem_shared_secret
okm        = HKDF-SHA-256(salt, ikm, info = "KEMVYRA hybrid KEM v1", 32 bytes)
```

- Domain separation: fixed label, distinct HKDF info.
- Transcript binding: every component is length-prefixed into the salt; substitution changes the key.
- No silent fallback: both secrets are required; dropping one changes the output.
- **Not a standardized hybrid KEM.** It has not been externally reviewed. X-Wing (also X25519 + ML-KEM-768) is a published alternative tracked in the research documents.

## HKDF-SHA-256 (RFC 5869)

Key derivation with explicit domain separation:

| Purpose | Info label |
|---------|------------|
| FEK wrap key | `KEMVYRA fek wrap v1` + header digest |
| Per-chunk key | `KEMVYRA chunk v1` + suite id + chunk index |
| Final record key | `KEMVYRA final v1` + suite id |

## AES-256-GCM (SP 800-38D)

AEAD used for the FEK wrap and every content chunk (32-byte key, 12-byte nonce, 16-byte tag). Each key is used once: the FEK and per-chunk keys are unique, with random nonces on top.

## Standard vs project-defined

| Item | Origin |
|------|--------|
| ML-KEM-768, ML-DSA-65, X25519, HKDF, AES-GCM, Argon2id | Standardized (FIPS/RFC/SP) |
| Hybrid combiner | KEMVYRA-defined, **experimental** |
| `.kvy`, `KKEY`, `KSIG` container formats | KEMVYRA-defined, documented |

Using a standardized algorithm is not the same as a validated or secure system: implementation bugs, side channels and protocol misuse remain possible. See [Security-and-Limitations](Security-and-Limitations).
