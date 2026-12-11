# File Formats

Three KEMVYRA-defined binary formats. All integers are big-endian, all formats are versioned, and parsers reject unknown versions or algorithms explicitly.

## `.kvy` envelope (`KVY1`)

Streaming authenticated encryption of a whole file. Header layout (as implemented in `envelope.rs`):

```text
magic        [4]  "KVY1"
version      u8   1
suite        u8   1 = pqc (ML-KEM-768), 2 = hybrid (X25519 + ML-KEM-768)
flags        u8   0
reserved     u8   0
kem_ct_len   u32
kem_ct       [kem_ct_len]
eph_len      u32
eph          [eph_len]        (0 for pqc, 32 for hybrid)
salt_len     u32
salt         [salt_len]       (16..64)
wrap_nonce   [12]
chunk_count  u64
chunk_size   u32             (4096..16777216)
reserved2    u32  0
digest       [32]            SHA-256 of every preceding header byte
wrapped_len  u32
wrapped_fek  [wrapped_len]    AES-256-GCM of the 32-byte FEK (48 bytes total)
```

Then per chunk: `index u64`, `plaintext_len u32`, `nonce [12]`, `ciphertext_len u32`, `ciphertext` (plaintext + 16-byte tag). Finally a `KVYF` record: `chunk_count u64`, header `digest [32]`, `nonce [12]`, `tag_len u32`, `tag`.

Properties: truncation, reordering, duplication and header substitution are detected; every length is bounded before allocation; a failed decryption leaves no partial output file.

## `KKEY` key file

Versioned key storage (`kemvyra-keystore`):

```text
magic        [4]  "KKEY"
version      u8   1
kind         u8   key kind id
protection   u8   0 = none, 1 = Argon2id
reserved     u8   0
[if Argon2id] salt [16], m_kib u32, t u32, p u32, nonce [12]
payload_len  u32
payload      [payload_len]   (raw key, or AES-256-GCM sealed with Argon2id-derived KEK)
digest       [32]            SHA-256 of every preceding byte
```

- Public keys must be unprotected; secret keys may be raw or sealed.
- Argon2id parameters are validated on read (m_kib 8..=1048576, t 1..=64, p 1..=16) before use.
- On Unix, secret files are written with mode 0600. Windows ACLs are not modified - a documented limitation.

## `KSIG` signature file

Detached ML-DSA-65 signature container (`kemvyra-signatures`):

```text
magic     [4]  "KSIG"
version   u8   1
alg       u8   1 = ML-DSA-65
sig_len   u32
sig       [sig_len]   (3309)
digest    [32]        SHA-256 of every preceding byte
```

## Compatibility rules

- Version bytes are checked; an unknown version returns `UnsupportedVersion`, an unknown algorithm/suite returns `UnsupportedAlgorithm`.
- No format is reinterpreted in place: any change is a new version with a documented layout.
- `inspect` reads headers only - it does not authenticate or decrypt content.
- The C ABI and the formats are independent contracts: the ABI is `KEMVYRA_FFI_VERSION 1`; each format has its own version byte.
