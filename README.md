# blood-http-quota

[![Blood checks](https://github.com/mstuart/blood-http-quota/actions/workflows/check.yml/badge.svg?branch=main)](https://github.com/mstuart/blood-http-quota/actions/workflows/check.yml)

Share an API cooldown across workers. When one request gets a 429, tell the scheduler how long to wait before it sends another request against the same budget.

[Install](#install) · [Get started](docs/pages/start.md) · [Quota guide](docs/pages/guide.md) · [API reference](docs/pages/api.md) · [Examples](#run-all-examples)

## One worker gets a 429

One scheduler owns a `Gate`. All workers ask it for permission to send. The first worker reports `Retry-After: 12` at second 1.

```blood
namespace examples

test "share an upstream cooldown between workers" {
    let gate = httpquota.Gate.new()
    let api = gate.add(10, 60, 0)?
    let call = [httpquota.Charge { bucket: api }]
    assert gate.acquire(call, 0)? == .Granted
    gate.retry_after(api, "12", 1700000000, 1)?
    assert gate.acquire(call, 2)? == .Wait(11)
    assert gate.acquire(call, 13)? == .Granted
    assert gate.inspect(api, 13)?.remaining == 8
}
```

The second worker checks at second 2 and has 11 seconds left to wait. It checks again at second 13 and gets permission. Two grants consumed two credits. The wait consumed none.

## Install

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a C compiler supported by Blood. Run the following commands in the directory containing your application's `package.blood`.

```sh
blood pkg add https://github.com/mstuart/blood-http-quota.git --name=httpquota --rev=c8d27bdeb37025e50157b525ac733645549faf56
blood check --frozen
```

The first install fetches [blood-http-headers](https://github.com/mstuart/blood-http-headers) as a dependency. Neither package needs runtime capabilities. Commit `package.blood` and `package.lock` together.

Save [this test](examples/workers_tests.blood) in your package's source directory. Replace `namespace examples` with your package's namespace and run `blood test --engine native --frozen`. To start from an empty directory, follow [Get started](docs/pages/start.md).

## Decide what to charge

| Budget | How to model it |
| --- | --- |
| Requests per account | Create a bucket with `add`. Use its ID for every worker on that account. |
| Calls per endpoint | Add a second bucket and include both charges in the same `acquire` call. |
| Tokens per minute | Set the token charge's `cost` to the number of tokens to reserve. |

`.Granted` debits every bucket. `.Wait(seconds)` tells you when to ask again. A different worker may use the credits first, so check again before sending. To cancel a queued request, drop the waiting job. The gate never sleeps or sends traffic.

## Use the right clock

Pass nondecreasing whole seconds as `now` for every bucket in a gate. A monotonic clock works well. The `unix` argument is wall time in Unix seconds. The gate uses it only to translate response dates and provider reset times into delays.

Serialize changes through a single scheduler or lock. State lives in one process. The gate doesn't coordinate replicas, enforce fairness, or refund canceled grants.

## Try another case

- [Reserve requests and tokens together](examples/budgets_tests.blood) without spending one budget when the other is empty.
- [Apply GitHub's reset headers](examples/github_tests.blood) to an account budget.
- [Handle an HTTP date](examples/dates_tests.blood) instead of a delay in seconds.
- [Recover from an invalid header](examples/retry_tests.blood) without starting a retry loop.

## Run all examples

From the repository root, run the [example project](examples/) with its [pinned dependencies](examples/package.blood). The first run needs GitHub access.

```sh
cd examples
blood pkg lock
blood check --frozen
blood test --engine native --frozen
```

Expect `passed=5` and `failed=0`. To test local changes, return to the repository root and run `bash scripts/check-examples.sh`.

## Verify a checkout

From the library root, run the package tests and then the examples. The examples script installs your working source in a temporary project with a fresh package cache. It needs network access to fetch dependencies.

```sh
blood pkg fetch
blood check --frozen
blood lint --frozen
blood test --engine native --frozen
bash scripts/check-examples.sh
```

### Preview the documentation

Use Node.js 24, npm, and Info-ZIP. Run these commands from the library root and open [the local site](http://127.0.0.1:4183).

```sh
cd docs
npm ci --ignore-scripts
npm run check
npx playwright install chromium
npm test
npm start
```

## License

[MIT](LICENSE) © 2026 mstuart.
