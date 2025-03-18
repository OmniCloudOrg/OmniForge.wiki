# mod (src/interfaces/agent)

Path: `src/interfaces/agent/mod.rs`

## Table of Contents

* [enum ClientError](#enum-ClientError)
* [struct ContainerClient](#struct-ContainerClient)
* [fn new](#fn-new)
* [async fn create_vm](#async-fn-create_vm)
* [async fn start_vm](#async-fn-start_vm)
* [async fn delete_vm](#async-fn-delete_vm)
* [async fn has_vm](#async-fn-has_vm)
* [async fn configure_networks](#async-fn-configure_networks)
* [async fn create_disk](#async-fn-create_disk)
* [async fn attach_disk](#async-fn-attach_disk)
* [async fn delete_disk](#async-fn-delete_disk)
* [async fn detach_disk](#async-fn-detach_disk)
* [async fn has_disk](#async-fn-has_disk)
* [async fn set_metadata](#async-fn-set_metadata)
* [async fn create_snapshot](#async-fn-create_snapshot)
* [async fn delete_snapshot](#async-fn-delete_snapshot)
* [async fn has_snapshot](#async-fn-has_snapshot)
* [async fn get_disks](#async-fn-get_disks)
* [async fn get_vm](#async-fn-get_vm)
* [async fn reboot_vm](#async-fn-reboot_vm)
* [async fn snapshot_disk](#async-fn-snapshot_disk)
* [async fn get_snapshots](#async-fn-get_snapshots)

## Public Items

### enum ClientError

#### Definition

```rust
pub enum ClientError {
    #[error("HTTP request failed: {0}")]
    RequestError(#[from] ReqwestError),
    #[error("Server returned error: {0}")]
    ServerError(String),
    #[error("Failed to parse response: {0}")]
    ParseError(#[from] serde_json::Error),
}
```

### struct ContainerClient

#### Definition

```rust
pub struct ContainerClient {
    client: Client,
    base_url: String,
}
```

### fn new

#### Definition

```rust
    pub fn new(base_url: impl Into<String>) -> Self {
        Self {
    // ... function body
}
```

### async fn create_vm

#### Definition

```rust
    pub async fn create_vm(
        &self,
        guest_id: impl Into<String>,
        memory_mb: i32,
        os_type: impl Into<String>,
        resource_pool: impl Into<String>,
        datastore: impl Into<String>,
        vm_name: impl Into<String>,
        cpu_count: i32,
    ) -> Result<String, ClientError> {
    // ... function body
}
```

### async fn start_vm

#### Definition

```rust
    pub async fn start_vm(&self, vm_name: impl Into<String>) -> Result<String, ClientError> {
        let command = CpiCommandType::StartVM {
    // ... function body
}
```

### async fn delete_vm

#### Definition

```rust
    pub async fn delete_vm(&self, vm_name: impl Into<String>) -> Result<String, ClientError> {
        let command = CpiCommandType::DeleteVM {
    // ... function body
}
```

### async fn has_vm

#### Definition

```rust
    pub async fn has_vm(&self, vm_name: impl Into<String>) -> Result<String, ClientError> {
        let command = CpiCommandType::HasVM {
    // ... function body
}
```

### async fn configure_networks

#### Definition

```rust
    pub async fn configure_networks(
        &self,
        vm_name: impl Into<String>,
        network_index: i32,
        network_type: impl Into<String>,
    ) -> Result<String, ClientError> {
    // ... function body
}
```

### async fn create_disk

#### Definition

```rust
    pub async fn create_disk(
        &self,
        size_mb: i32,
        disk_path: impl Into<String>,
    ) -> Result<String, ClientError> {
    // ... function body
}
```

### async fn attach_disk

#### Definition

```rust
    pub async fn attach_disk(
        &self,
        vm_name: impl Into<String>,
        controller_name: impl Into<String>,
        port: i32,
        disk_path: impl Into<String>,
    ) -> Result<String, ClientError> {
    // ... function body
}
```

### async fn delete_disk

#### Definition

```rust
    pub async fn delete_disk(
        &self,
        vm_name: impl Into<String>,
        disk_path: impl Into<String>,
    ) -> Result<String, ClientError> {
    // ... function body
}
```

### async fn detach_disk

#### Definition

```rust
    pub async fn detach_disk(
        &self,
        vm_name: impl Into<String>,
        controller_name: impl Into<String>,
        port: i32,
    ) -> Result<String, ClientError> {
    // ... function body
}
```

### async fn has_disk

#### Definition

```rust
    pub async fn has_disk(
        &self,
        vm_name: impl Into<String>,
        disk_path: impl Into<String>,
    ) -> Result<String, ClientError> {
    // ... function body
}
```

### async fn set_metadata

#### Definition

```rust
    pub async fn set_metadata(
        &self,
        vm_name: impl Into<String>,
        key: impl Into<String>,
        value: impl Into<String>,
    ) -> Result<String, ClientError> {
    // ... function body
}
```

### async fn create_snapshot

#### Definition

```rust
    pub async fn create_snapshot(
        &self,
        vm_name: impl Into<String>,
        snapshot_name: impl Into<String>,
    ) -> Result<String, ClientError> {
    // ... function body
}
```

### async fn delete_snapshot

#### Definition

```rust
    pub async fn delete_snapshot(
        &self,
        vm_name: impl Into<String>,
        snapshot_name: impl Into<String>,
    ) -> Result<String, ClientError> {
    // ... function body
}
```

### async fn has_snapshot

#### Definition

```rust
    pub async fn has_snapshot(
        &self,
        vm_name: impl Into<String>,
        snapshot_name: impl Into<String>,
    ) -> Result<String, ClientError> {
    // ... function body
}
```

### async fn get_disks

#### Definition

```rust
    pub async fn get_disks(&self, vm_name: impl Into<String>) -> Result<String, ClientError> {
        let command = CpiCommandType::GetDisks {
    // ... function body
}
```

### async fn get_vm

#### Definition

```rust
    pub async fn get_vm(&self, vm_name: impl Into<String>) -> Result<String, ClientError> {
        let command = CpiCommandType::GetVM {
    // ... function body
}
```

### async fn reboot_vm

#### Definition

```rust
    pub async fn reboot_vm(&self, vm_name: impl Into<String>) -> Result<String, ClientError> {
        let command = CpiCommandType::RebootVM {
    // ... function body
}
```

### async fn snapshot_disk

#### Definition

```rust
    pub async fn snapshot_disk(
        &self,
        disk_path: impl Into<String>,
        snapshot_name: impl Into<String>,
    ) -> Result<String, ClientError> {
    // ... function body
}
```

### async fn get_snapshots

#### Definition

```rust
    pub async fn get_snapshots(&self, vm_name: impl Into<String>) -> Result<String, ClientError> {
        let command = CpiCommandType::GetSnapshots {
    // ... function body
}
```

