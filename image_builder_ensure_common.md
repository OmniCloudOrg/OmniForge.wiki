# common (src/image_builder/ensure)

Path: `src/image_builder/ensure/common.rs`

## Table of Contents

* [fn get_platform](#fn-get_platform)
* [struct InstallationStatus](#struct-InstallationStatus)

## Public Items

### fn get_platform

#### Definition

```rust
pub fn get_platform() -> String {
    if cfg!(target_os = "windows") {
    // ... function body
}
```

### struct InstallationStatus

#### Definition

```rust
pub struct InstallationStatus {
    pub node: bool,
    pub npm: bool,
    pub docker: bool,
    pub devcontainers: bool,
}
```

