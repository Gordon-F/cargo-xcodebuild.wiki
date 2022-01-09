### Project setup

Make sure your `Cargo.toml` contains `staticlib` crate type and required build targets:
```toml
[package]
name = "cargo_xcodebuild_minimal_example"
version = "0.1.0"
edition = "2021"

[lib]
# Required
crate-type = ["staticlib"]

[dependencies]

[package.metadata.ios]
# Required
build_targets = ["aarch64-apple-ios"]
```

And `lib.rs` contains `main_rs` function:
```rust
#[no_mangle]
pub extern "C" fn main_rs() {
    // start game code here
}
```
