# Rust workspace

- Cargo is the build and test system. The workspace is in the repository root.
- Crates live in `crates/`.
- Build all workspace crates:
  `cargo build --workspace`
- Run the Rust test suite:
  `cargo test --workspace`
- Build the asset pipeline:
  `cargo build --release -p nanite-bake-rs`
- Build the viewer:
  `cargo build -p nanite-viewer-rs`
- Viewer shaders are embedded with `include_str!`; rebuild the viewer after any `.wgsl` change.
- `Cargo.lock` is committed for reproducible builds.
