# API reference

Use the `httpquota` namespace with Blood 0.0.27. The [guide](guide.md) shows how to combine these calls. The signatures below show public members only.

## Limits

Up to `MAX_BUCKETS` (256) stable buckets belong to each gate. Monotonic times and costs use unsigned 64-bit integers. The wall clock for `retry_after` uses signed Unix seconds. Supply 1–256 distinct charges per acquisition. Provider counts accept up to 64 bytes. Use one serialized owner. The gate has no implicit clock or lock.

## Functions and methods

### Gate.bucket_count

Return the number of configured buckets including exhausted or paused ones.

```text
pub fn Gate.bucket_count(gate: Gate) -> u64
```

### Gate.inspect_all

Read every bucket at the same time, in ID order. The result is empty for a new gate. The gate clock stays unchanged.

```text
pub fn Gate.inspect_all(gate: Gate, now: u64) -> Vec<Snapshot> fails { Error }
```

### Gate.pause_many

Pause distinct bucket IDs together. Longer existing pauses remain in effect. Empty batches fail with `InvalidBucket`. Duplicates, excess IDs, invalid times and overflow leave the whole batch unchanged.

```text
pub fn Gate.pause_many(mut gate: Gate, ids: [u64], delay: u64, now: u64) fails { Error }
```

### Gate.preview

Compute the same decision as `acquire` without spending credit or advancing time. The decision is advisory. Call `acquire` again before sending work.

```text
pub fn Gate.preview(gate: Gate, charges: [Charge], now: u64) -> Decision fails { Error }
```

### Gate.retry_after_many

Parse one Retry-After value for multiple buckets. The same clock conversion as `retry_after` applies. An invalid hint leaves the clock and all buckets unchanged.

```text
pub fn Gate.retry_after_many(mut gate: Gate, ids: [u64], value: str, unix: i64, now: u64) fails { Error }
```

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

Create an empty gate. Call `add` before the first acquisition.

```text
pub fn Gate.new() -> Gate
```

### Gate.observe

Pass `X-RateLimit-Remaining` and `X-RateLimit-Reset` together. The reset is an absolute Unix timestamp in seconds. A response can lower the active budget or extend the window, never grant new credits.

```text
pub fn Gate.observe(mut gate: Gate, id: u64, remaining: str, reset: str, unix: u64, now: u64) fails { Error }
```

### Gate.pause

Apply a shared pause without shortening an outstanding pause.

```text
pub fn Gate.pause(mut gate: Gate, id: u64, delay: u64, now: u64) fails { Error }
```

### Gate.retry_after

Pass `Retry-After` as whole seconds or an IMF-fixdate such as `Wed, 21 Oct 2015 07:28:00 GMT`. The parser rejects fractional seconds. Supply the current Unix time in `unix` to convert a date into a delay. The gate enforces the delay from monotonic time `now`.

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

`resets_at` and `blocked_until` are absolute gate times in seconds. A zero `blocked_until` means no cooldown is active. A nonzero balance can still be blocked.

```text
pub struct Snapshot {
    pub remaining: u64
    pub resets_at: u64
    pub blocked_until: u64
}
```

## Understand a rejected reservation

| Error             | How to recover                                                                                      |
| ----------------- | --------------------------------------------------------------------------------------------------- |
| `InvalidWindow`   | Set both window duration and capacity above zero.                                                   |
| `InvalidCost`     | Send at least one charge. Keep each cost between one and its bucket capacity.                       |
| `InvalidBucket`   | Use a bucket ID from the same gate. An ID is a numeric index, so the wrong gate may also accept it. |
| `DuplicateBucket` | Combine costs for a bucket into one charge before calling `acquire`.                                |
| `TooManyBuckets`  | Limit the gate to 256 buckets and a request to 256 charges.                                         |
| `InvalidHeader`   | Handle unusable provider feedback with a bounded fallback delay or stop the job.                    |
| `ClockReversed`   | Sample the monotonic clock when the scheduler processes the event.                                  |
| `Overflow`        | Check units and bounds. A delay or reset would exceed `u64`.                                        |

A failed acquisition leaves balances unchanged. A successful `.Wait` advances the gate's clock even though it spends no credits. `inspect` computes a snapshot without advancing that clock.
