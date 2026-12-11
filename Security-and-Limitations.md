# Security and Limitations

Read this before trusting KEMVYRA with anything important.

> KEMVYRA v0.1.0 is experimental. It has not undergone a complete independent cryptographic security audit and must not be relied upon as the sole protection for production-critical or highly sensitive data.

## What is established

- 81 automated tests pass (unit, integration, property, negative, CLI process, FFI), plus fuzz targets, Miri on the core crate and AddressSanitizer on the encryption crate.
- `cargo audit` / `cargo deny` report no known vulnerabilities in the dependency graph at the last check.
- Envelope tampering, truncation, reordering and header substitution are covered by tests and rejected.
- The C boundary validates pointers and lengths and catches panics.

## What is **not** established

- **No independent cryptographic audit** of the design or the code.
- **The hybrid construction is experimental.** It is KEMVYRA-defined, not a standardized hybrid KEM, and has not been externally reviewed.
- **Official KAT coverage is incomplete.** X25519 is checked against RFC 7748 vectors; ML-KEM and ML-DSA are not yet checked against NIST ACVP vectors.
- **Differential testing has not been completed** against a second implementation.
- **Side-channel resistance is not comprehensively established.** The review was preliminary (code inspection); no timing measurements or power analysis were performed. Constant-time behavior relies on upstream crates.
- **Windows key-file protection is incomplete.** Secret files get mode 0600 on Unix; Windows ACLs are not hardened.
- **No FIPS validation.** No CMVP certificate exists. Using a FIPS-standardized algorithm is not FIPS validation.
- **No complete quantum security claim.** Post-quantum algorithms address known quantum threats; they do not make a system unbreakable.

## Standard algorithm vs secure system

Using ML-KEM or ML-DSA means using a standardized primitive - not that the resulting system is secure. Security also depends on key management, randomness, side channels, implementation bugs, protocol composition and the surrounding operating system. KEMVYRA's own composition (hybrid combiner, container formats, FFI) is part of the trust base and is the least reviewed part.

## Threat model summary

Assets: private keys, plaintext, the FEK and derived keys, signatures, key files, format integrity.

Adversaries: passive (reads ciphertexts), active (modifies/truncates/reorders/replays), local (process memory, file theft), supply-chain.

Assumed trusted: the OS CSPRNG, OS file permissions, the RustCrypto/dalek implementations, and the user's protection of keys and passwords. See `THREAT_MODEL.md`.

## Practical guidance

- Use strong, unique passwords for protected key files.
- Back up keys; loss is unrecoverable.
- Treat authentication failures as hard errors.
- Prefer the Docker profiles for reproducible builds.
- For production-critical data: wait for external review, or wrap KEMVYRA with a separately audited system; do not rely on it alone.
- Report vulnerabilities privately (see `SECURITY.md`), never in a public issue.

## Known functional limits

- The hybrid combiner is unstandardized (a standardized alternative, X-Wing, is tracked).
- No global anti-replay for files: freshness must be added by the caller.
- In-memory APIs hold the whole plaintext in RAM; use the file APIs for large data.
- The embedded/IoT path is a future direction only - nothing exists for microcontrollers.
