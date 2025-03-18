# mod (src/api)

Path: `src/api/mod.rs`

## Table of Contents

* [struct DeployPermissions](#struct-DeployPermissions)
* [fn deploy_permissions](#fn-deploy_permissions)
* [async fn build](#async-fn-build)

## Public Items

### struct DeployPermissions

#### Definition

```rust
pub struct DeployPermissions {
    max_file_count: u64
}
```

### fn deploy_permissions

#### Definition

```rust
pub fn deploy_permissions() -> Result<rocket::serde::json::Json<DeployPermissions>,Status> {

    Ok(rocket::serde::json::Json(DeployPermissions::default()))
}

#[post("/app/<app_id>/build", data = "<data>")]
pub async fn build<'a>(app_id: String, content_type: &ContentType, data: Data<'a>) -> Result<Status,Status> {
    // ... function body
}
```

### async fn build

#### Definition

```rust
pub async fn build<'a>(app_id: String, content_type: &ContentType, data: Data<'a>) -> Result<Status,Status> {
    println!("Starting deploy handler");
```

