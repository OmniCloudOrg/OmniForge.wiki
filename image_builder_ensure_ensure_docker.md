# ensure_docker (src/image_builder/ensure)

Path: `src/image_builder/ensure/ensure_docker.rs`

## Table of Contents

* [fn install_docker_platform](#fn-install_docker_platform)

## Public Items

### fn install_docker_platform

#### Definition

```rust
pub fn install_docker_platform() -> io::Result<()> {
    let platform = get_platform();
```

