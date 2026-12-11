# Getting Started

## Prerequisites

- **Rust 1.88 or newer.** The workspace declares MSRV 1.88 (verified with a 1.88 toolchain); the pinned toolchain in `rust-toolchain.toml` is 1.98.1, which is what has been tested.
  Install with [rustup](https://rustup.rs).
- A C compiler (gcc/clang) only if you want to build the C FFI example.
- **Optional:** Docker Desktop for the containerized profiles.

## Get the source

```bash
git clone https://github.com/Ghourchiani/KEMVYRA.git
cd KEMVYRA
```

## Build and test

```bash
cargo check --workspace --all-targets
cargo test --workspace
cargo build --release
```

The binary lands at `target/release/kemvyra` (Windows: `kemvyra.exe`).

## Quality gate (what maintainers run)

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo doc --workspace --no-deps
```

## Run the examples

The facade crate ships runnable examples:

```bash
cargo run -p kemvyra --example file_encryption
cargo run -p kemvyra --example hybrid_roundtrip
cargo run -p kemvyra --example sign_verify
```

## First CLI steps

```bash
kemvyra version
kemvyra keygen --out keys --mode hybrid
kemvyra encrypt --input report.pdf --output report.kvy \
  --kem-pub keys/kem.pub --x25519-pub keys/x25519.pub
kemvyra decrypt --input report.kvy --output report.pdf \
  --kem-key keys/kem.key --x25519-key keys/x25519.key
```

See [CLI-Guide](CLI-Guide) for every command.

## Docker-first workflow (optional)

```bash
docker compose run --rm dev cargo check --workspace
docker compose run --rm test
docker compose run --rm ffi
docker compose run --rm security
docker compose run --rm docs
docker compose run --rm benchmark
docker compose run --rm fuzz
docker compose run --rm dev bash
```

## Using it as a dependency

The crates are not published to crates.io yet. Use a path dependency:

```toml
[dependencies]
kemvyra = { path = "../KEMVYRA/crates/kemvyra", features = ["full"] }
```

Then `use kemvyra::prelude::*;` and see the README examples. Note that the prelude re-exports a `Result` alias, so write `std::result::Result` in `fn main()` when both are in scope.

## Troubleshooting

- **Wrong toolchain?** `rustup show` - `rust-toolchain.toml` pins 1.98.1; MSRV 1.88 also builds.
- **Linker error in the C example?** The `ffi` Docker profile builds the library and sets the library path for you; see [FFI-Guide](FFI-Guide).
- **Docker daemon not running?** Start Docker Desktop before the Compose commands.
