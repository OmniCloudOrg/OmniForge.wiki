# mod (src/deployment)

Path: `src/deployment/mod.rs`

## Table of Contents

* [struct Session](#struct-Session)
* [async fn main](#async-fn-main)

## Public Items

### struct Session

#### Definition

```rust
pub struct Session {
    session: client::Handle<Client>,
}
```

### async fn main

#### Definition

```rust
pub async fn main() -> Result<()> {
    // Parse command line arguments
    let args = parse_args()?;
```

