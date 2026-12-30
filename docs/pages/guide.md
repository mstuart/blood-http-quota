# Quota guide

Reserve several budgets in one call and share a server cooldown across workers.

Run `bash scripts/check-examples.sh` in the library root to run all examples together in a temporary consumer package. Start with the [installation instructions](start.md).

## Schedule requests

Give one scheduler exclusive access to a `Gate`. Create a bucket for each account, endpoint, or token budget. Keep the returned IDs with that gate. Use whole monotonic seconds for `now` across all calls. Use Unix seconds for the wall clock when interpreting absolute response dates.

1. Call `acquire` with every charge for the request. A grant debits all buckets together. A wait or error consumes no credit.
2. Send the request on `.Granted`. On `.Wait(seconds)`, schedule another attempt and check again. A wait doesn't reserve a place in a queue. Cancel by dropping the waiting job.
3. Apply `retry_after` to the affected bucket when the server asks clients to pause. Use `observe` for the GitHub pair `X-RateLimit-Remaining` and `X-RateLimit-Reset`. The reset value must be a Unix timestamp in seconds.

The gate never sleeps or performs I/O. It doesn't provide a mutex, persistence, cross-process synchronization, fairness or automatic refunds. Reset the state explicitly when you replace an account or change its quota.

## Interpret deadlines

Local windows start at `add` and advance by fixed durations, including across idle periods. Cooldowns survive window resets. The gate returns the longest applicable delay. An unexpired server window can extend the current deadline and reduce remaining credits. A late response can't raise the available budget. This conservative rule may keep credits unavailable longer than the server requires.

A gate holds up to 256 stable bucket IDs. A call accepts 1–256 distinct charges, each from one unit up to its bucket capacity. Invalid headers, clock reversal and timestamp overflow fail before the gate changes. Treat an error as a scheduling decision for your application. Never retry in a tight loop.

See the [GitHub rate limit documentation](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api) and [Retry-After](https://www.rfc-editor.org/rfc/rfc9110#section-10.2.3).

## Reserve request and token budgets together

A token shortage must leave the request budget unchanged. Combine both charges in one acquisition.

```blood
namespace examples

test "reserve request and token budgets together" {
    let gate = httpquota.Gate.new()
    let calls = gate.add(20, 60, 0)?
    let tokens = gate.add(1000, 30, 0)?
    let job = [
        httpquota.Charge { bucket: calls },
        httpquota.Charge { bucket: tokens, cost: 600 },
    ]
    assert gate.acquire(job, 2)? == .Granted
    assert gate.acquire(job, 3)? == .Wait(27)
    assert gate.inspect(calls, 3)?.remaining == 19
    assert gate.acquire(job, 30)? == .Granted
}
```

## Extend a window from GitHub rate limit headers

Pass decimal remaining units and an absolute Unix reset in seconds. Ignore expired observations and never credit an active window from a late response.

```blood
namespace examples

test "extend a window from GitHub rate limit headers" {
    let gate = httpquota.Gate.new()
    let core = gate.add(60, 60, 0)?
    gate.observe(core, "0", "1700000120", 1700000000, 10)?
    assert gate.acquire([httpquota.Charge { bucket: core }], 20)? == .Wait(110)
    assert gate.inspect(core, 130)?.remaining == 60
}
```

## Translate an absolute Retry-After date

Convert an HTTP date using the current wall clock. Keep the scheduling deadline on the monotonic clock.

```blood
namespace examples

test "translate an absolute Retry-After date" {
    let gate = httpquota.Gate.new()
    let bucket = gate.add(20, 60, 1)?
    gate.retry_after(bucket, "Sun, 06 Nov 1994 08:49:37 GMT", 784111770, 1)?
    assert gate.inspect(bucket, 1)?.blocked_until == 8
}
```

## Handle an invalid delay

`Retry-After: 1.5` isn't a whole number of seconds. This example chooses a five-second fallback, then another response extends the pause. When the first timer fires at second 12, the worker must still wait. Set a retry budget in the scheduler so a bad upstream response can't keep a job alive forever.

```blood
namespace examples

test "avoid a retry loop when Retry-After is malformed" {
    let gate = httpquota.Gate.new()
    let api = gate.add(60, 60, 0)?
    let later = try gate.retry_after(api, "1.5", 1700000000, 7)
    match later {
        .Ok(_) => (),
        .Err(.InvalidHeader) => gate.pause(api, 5, 7)?,
        .Err(_) => { assert false; return },
    }

    let call = [httpquota.Charge { bucket: api }]
    assert gate.acquire(call, 8)? == .Wait(4)
    gate.pause(api, 10, 9)?
    assert gate.acquire(call, 12)? == .Wait(7)
    assert gate.acquire(call, 19)? == .Granted
}
```

See the [API reference](api.md) for signatures and error handling.

## Choose work without spending credit

When several queues share a gate, use `preview(charges, now)` for each candidate at the same clock reading. A wait of 12 seconds for one candidate need not prevent a different queue from running. Select a candidate, then call `acquire` and send only on `.Granted`. Two previews can both see the same last credit.

Use `inspect_all(now)` for a consistent dashboard. Entry zero belongs to bucket zero. A positive balance can still have an active cooldown. If the provider says a 429 applies to both a tenant and an endpoint, pass those two IDs to `retry_after_many`. For a locally chosen fallback delay, use `pause_many`. Include only affected buckets. Both methods validate the whole batch before changing any deadline.
