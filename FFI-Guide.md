# FFI Guide (C ABI)

The C ABI lives in `kemvyra-ffi` (the only crate that contains `unsafe`). It is frozen at version 1 (`KEMVYRA_FFI_VERSION 1` in the header).

## Header

`crates/kemvyra-ffi/include/kemvyra.h` is the contract. Core types:

```c
typedef struct { uint8_t *ptr; size_t len; } kemvyra_buffer;
```

The struct layout and the numeric error codes are frozen for v1. No `bool`, `String` or `Vec` crosses the boundary - only byte buffers and integers.

## Functions

| Function | Purpose |
|----------|---------|
| `kemvyra_version()` | Static NUL-terminated version string (do not free). |
| `kemvyra_last_error()` | Thread-local last error message (valid until the next call on that thread). |
| `kemvyra_kem_keygen(pk, sk)` | ML-KEM-768 keypair (pk 1184 bytes, sk 64-byte seed). |
| `kemvyra_kem_encapsulate(pk, ct, ss)` | Ciphertext (1088) + shared secret (32). |
| `kemvyra_kem_decapsulate(sk, ct, ss)` | Shared secret (implicit rejection for bad ciphertexts). |
| `kemvyra_encrypt(plaintext, recipient_pk, envelope)` | Encrypt to a `.kvy` envelope (pqc mode in v1). |
| `kemvyra_decrypt(envelope, identity_sk, plaintext)` | Decrypt a pqc envelope. |
| `kemvyra_sign(message, signing_sk, signature)` | ML-DSA-65 signature (3309 bytes). |
| `kemvyra_verify(message, signature, public_key)` | Verify; `KEMVYRA_ERR_AUTH` when invalid. |
| `kemvyra_free_buffer(buf)` | Release an output buffer; safe on a zeroed buffer. |

## Error codes

| Code | Name | Meaning |
|------|------|---------|
| 0 | `KEMVYRA_OK` | Success |
| 1 | `KEMVYRA_ERR_NULL` | Null pointer or inconsistent pointer/length |
| 2 | `KEMVYRA_ERR_LENGTH` | Invalid length |
| 3 | `KEMVYRA_ERR_AUTH` | Authentication failed |
| 4 | `KEMVYRA_ERR_FORMAT` | Invalid encoding |
| 5 | `KEMVYRA_ERR_UNSUPPORTED` | Unsupported version/algorithm |
| 6 | `KEMVYRA_ERR_IO` | I/O error |
| 7 | `KEMVYRA_ERR_INTERNAL` | Internal error or caught panic |
| 8 | `KEMVYRA_ERR_STATE` | Invalid state |
| 9 | `KEMVYRA_ERR_OVERFLOW` | Length overflow |

## Memory ownership

- **Outputs** are allocated by Rust; C must free each exactly once with `kemvyra_free_buffer`. Freeing zeroizes the buffer first.
- **Inputs** are borrowed for the call and never retained.
- Passing a pointer not returned by this library to `kemvyra_free_buffer` is undefined behavior.

## Build and link

```bash
cargo build -p kemvyra-ffi --release
# Linux:   target/release/libkemvyra_ffi.so
# Windows: target/release/kemvyra_ffi.dll (+ import library)
# macOS:   target/release/libkemvyra_ffi.dylib
```

The C example in `examples/c` (with its `Makefile`) shows the include path and linker flags. In Docker, `docker compose run --rm ffi` builds the release library, compiles the example with `cc`, runs it, and then runs the Rust-side FFI tests.

## Example (C)

```c
#include "kemvyra.h"

kemvyra_buffer pk = {0}, sk = {0}, ct = {0}, ss = {0};
if (kemvyra_kem_keygen(&pk, &sk) != KEMVYRA_OK) {
    /* see kemvyra_last_error() */
}
kemvyra_kem_encapsulate(&pk, &ct, &ss);
kemvyra_free_buffer(&pk);
kemvyra_free_buffer(&sk);
kemvyra_free_buffer(&ct);
kemvyra_free_buffer(&ss);
```

## Safety properties and limits

- Every entry point validates pointer/length pairs before dereferencing and runs inside `catch_unwind`: a panic becomes `KEMVYRA_ERR_INTERNAL`, never an unwind into C.
- The caller guarantees that input memory is readable and output slots are writable for the duration of the call.
- ABI limitations in v1: `kemvyra_encrypt`/`kemvyra_decrypt` use pqc mode only; hybrid envelopes are produced by the CLI or the Rust API. There is no streaming API over the C boundary.
