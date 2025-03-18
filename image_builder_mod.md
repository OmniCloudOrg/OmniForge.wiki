# mod (src/image_builder)

Path: `src/image_builder/mod.rs`

## Table of Contents

* [struct DevContainer](#struct-DevContainer)
* [struct FeatureData](#struct-FeatureData)
* [fn build_devcontainer](#fn-build_devcontainer)
* [fn scan_and_build](#fn-scan_and_build)

## Public Items

### struct DevContainer

#### Definition

```rust
pub struct DevContainer {
    pub name: String,
    pub image: String,
    pub features: HashMap<String, Option<FeatureData>>,
}
```

### struct FeatureData

#### Definition

```rust
pub struct FeatureData {
    pub version: Option<String>,
}
```

### fn build_devcontainer

#### Definition

```rust
pub fn build_devcontainer(devcontainer_path: &Path) -> Result<String> {
    println!("Final path: {}", devcontainer_path.display());
```

### fn scan_and_build

#### Definition

```rust
pub fn scan_and_build(path: &Path) -> Result<()> {
    if !path.exists() {
    // ... function body
}
```

