# API reference

Use the `httpquota` namespace with Blood 0.0.27. The [guide](guide.md) shows how to combine these calls. The signatures below show public members only.

## Limits

Up to 256 stable buckets belong to each gate. Time and costs use unsigned 64-bit integers. Supply 1–256 distinct charges per acquisition. Provider counts accept up to 64 bytes. Use one serialized owner. The gate has no implicit clock or lock.

## Functions and methods

### Gate.acquire

Debit every requested bucket together. A wait or error never consumes credit.

```text
pub fn Gate.acquire(mut gate: Gate, charges: [Charge], now: u64) -> Decision fails { Error }
```

### Gate.add

Start a local fixed window. Return the stable bucket number for this gate.

```text
pub fn Gate.add(mut gate: Gate, capacity: u64, seconds: u64, now: u64) -> u64 fails { Error }
```

### Gate.inspect

Inspect a bucket without reserving a request or advancing the gate clock.

```text
pub fn Gate.inspect(gate: Gate, id: u64, now: u64) -> Snapshot fails { Error }
```

### Gate.new

```text
pub fn Gate.new() -> Gate
```

### Gate.observe

Consume GitHub-style Remaining and Reset (Unix seconds) together. A response can lower the active budget or extend the window, never grant new credits.

```text
pub fn Gate.observe(mut gate: Gate, id: u64, remaining: str, reset: str, unix: u64, now: u64) fails { Error }
```

### Gate.pause

Apply a shared pause without shortening an outstanding pause.

```text
pub fn Gate.pause(mut gate: Gate, id: u64, delay: u64, now: u64) fails { Error }
```

### Gate.retry_after

Interpret Retry-After relative to a wall clock and enforce it on the gate clock.

```text
pub fn Gate.retry_after(mut gate: Gate, id: u64, value: str, unix: i64, now: u64) fails { Error }
```

## Types and errors

### Charge

A request may charge different amounts against its token and request budgets.

```text
pub struct Charge {
    pub bucket: u64
    pub cost: u64 = 1
}
```

### Decision

```text
pub enum Decision {
    Granted
    Wait(u64)
}
```

### Error

```text
pub enum Error {
    InvalidWindow
    InvalidCost
    InvalidBucket
    DuplicateBucket
    TooManyBuckets
    InvalidHeader
    ClockReversed
    Overflow
}
```

### Gate

All times are whole seconds. Serialize updates through one owner per gate.

```text
pub struct Gate  // opaque
```

### Snapshot

```text
pub struct Snapshot {
    pub remaining: u64
    pub resets_at: u64
    pub blocked_until: u64
}
```
