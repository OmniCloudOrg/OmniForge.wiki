# mod (src/image_builder/ensure)

Path: `src/image_builder/ensure/mod.rs`

## Table of Contents

* [mod common](#mod-common)
* [mod ensure_npm](#mod-ensure_npm)
* [mod ensure_docker](#mod-ensure_docker)
* [mod ensure_devcontainers_cli](#mod-ensure_devcontainers_cli)
* [fn ensure_installations](#fn-ensure_installations)

## Public Items

### mod common

#### Definition

```rust
pub mod common;
```

### mod ensure_npm

#### Definition

```rust
pub mod ensure_npm;
```

### mod ensure_docker

#### Definition

```rust
pub mod ensure_docker;
```

### mod ensure_devcontainers_cli

#### Definition

```rust
pub mod ensure_devcontainers_cli;
```

### fn ensure_installations

#### Definition

```rust
pub fn ensure_installations() -> Result<InstallationStatus> {
    let mut status = InstallationStatus {
    // ... function body
}
```

