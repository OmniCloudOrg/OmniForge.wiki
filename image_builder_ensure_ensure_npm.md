# ensure_npm (src/image_builder/ensure)

Path: `src/image_builder/ensure/ensure_npm.rs`

## Table of Contents

* [fn install_node_platform](#fn-install_node_platform)

## Public Items

### fn install_node_platform

#### Definition

```rust
pub fn install_node_platform() -> io::Result<()> {
    let platform = get_platform();
```

