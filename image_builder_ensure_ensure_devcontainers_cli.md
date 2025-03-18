# ensure_devcontainers_cli (src/image_builder/ensure)

Path: `src/image_builder/ensure/ensure_devcontainers_cli.rs`

## Table of Contents

* [fn install_devcontainers](#fn-install_devcontainers)

## Public Items

### fn install_devcontainers

#### Definition

```rust
pub fn install_devcontainers() -> io::Result<()> {
    Command::new("npm")
        .args(["install", "-g", "@devcontainers/cli"])
        .status()?;
```

