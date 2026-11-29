# FerroCluster

A Nanite-like rendering engine written in Rust.

## Build

```powershell
cargo build --workspace
cargo test --workspace
```

Build individual executables:

```powershell
cargo build --release -p nanite-bake-rs
cargo build -p nanite-viewer-rs
```

## Bake a model

The asset pipeline accepts glTF and outputs a `.fcc` blob:

```powershell
cargo run -p nanite-bake-rs -- --rebuild --out assets/models/bunny.fcc assets/models/bunny.gltf
cargo run -p nanite-bake-rs -- --verify assets/models/bunny.fcc
```

Run `cargo run -p nanite-bake-rs -- --help` for all baking options.

## Run the viewer

```powershell
cargo run -p nanite-viewer-rs -- --model bunny
cargo run -p nanite-viewer-rs -- --model assets/models/bunny.fcc
```

Run `cargo run -p nanite-viewer-rs -- --help` for viewer options.

