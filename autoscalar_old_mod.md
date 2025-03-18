# old_mod (src/autoscalar)

Path: `src/autoscalar/old_mod.rs`

## Table of Contents

* [mod proposal](#mod-proposal)
* [struct CurrentMetrics](#struct-CurrentMetrics)
* [struct HistoricalMetrics](#struct-HistoricalMetrics)
* [struct InstanceResources](#struct-InstanceResources)
* [struct ScalingConfig](#struct-ScalingConfig)
* [struct AutoScaler](#struct-AutoScaler)
* [fn new](#fn-new)
* [fn calculate_target_instances](#fn-calculate_target_instances)

## Public Items

### mod proposal

#### Definition

```rust
pub mod proposal;
```

### struct CurrentMetrics

#### Definition

```rust
pub struct CurrentMetrics {
    pub cpu_utilization:     VecDeque<f64>,
    pub ram_utilization:     VecDeque<f64>,
    pub client_count:        VecDeque<u32>,
    pub response_time_ms:    VecDeque<f64>,
    pub disk_bandwidth_mbps: VecDeque<f64>,
    pub network_latency_ms:  VecDeque<f64>,
    pub timestamp: DateTime<Utc>,
}
```

### struct HistoricalMetrics

#### Definition

```rust
pub struct HistoricalMetrics {
    pub cpu_utilization:     VecDeque<f64>,
    pub ram_utilization:     VecDeque<f64>,
    pub client_count:        VecDeque<u32>,
    pub response_time_ms:    VecDeque<f64>,
    pub disk_bandwidth_mbps: VecDeque<f64>,
    pub network_latency_ms:  VecDeque<f64>,
}
```

### struct InstanceResources

#### Definition

```rust
pub struct InstanceResources {
    pub cpu_cores:    u32,
    pub ram_gb:       u32,
    pub disk_iops:    u32,
    pub network_mbps: u32,
    pub max_clients:  u32,
}
```

### struct ScalingConfig

#### Definition

```rust
pub struct ScalingConfig {
    pub min_instances:           u32,
    pub max_instances:           u32,
    pub cpu_threshold:           f64,
    pub ram_threshold:           f64,
    pub response_time_threshold: f64,
    pub scale_up_factor:         f64,
    pub scale_down_factor:       f64,
    pub cooldown_minutes:        u32,
}
```

### struct AutoScaler

#### Definition

```rust
pub struct AutoScaler {
    config:            ScalingConfig,
    current_instances: u32,
    last_scale_time:   DateTime<Utc>,
}
```

### fn new

#### Definition

```rust
    pub fn new(config: ScalingConfig, current_instances: u32) -> Self {
        AutoScaler {
    // ... function body
}
```

### fn calculate_target_instances

#### Definition

```rust
    pub fn calculate_target_instances(&self,
        current:            &CurrentMetrics,
        historical:         &HistoricalMetrics,
        instance_resources: &InstanceResources,
    ) -> u32 {
    // ... function body
}
```

