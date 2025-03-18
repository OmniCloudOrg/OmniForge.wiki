# scanner (src/image_builder/image_gen)

Path: `src/image_builder/image_gen/scanner.rs`

## Table of Contents

* [struct ImageInfo](#struct-ImageInfo)
* [fn scan](#fn-scan)

## Public Items

### struct ImageInfo

#### Definition

```rust
pub struct ImageInfo {
    pub file_types: HashSet<String>,
}
```

### fn scan

#### Definition

```rust
pub fn scan(input_path: &str) -> Result<Vec<String>> {
    let mut _types: HashSet<String> = HashSet::new();
```

