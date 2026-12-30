# blood-http-quota

Reserve a call against several rate limits at once. When a worker sees `Retry-After`, apply that delay to its bucket so other workers know when they can send their next request.

[Get started](docs/pages/start.md) · [Quota guide](docs/pages/guide.md) · [API reference](docs/pages/api.md) · [Examples](examples/)

## Verify the package

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a C compiler supported by Blood. The package requests no capabilities. The first fetch downloads a pinned revision of [blood-http-headers](https://github.com/mstuart/blood-http-headers).

```sh
blood pkg fetch
blood check --frozen
blood lint --frozen
blood test --engine native --frozen
bash scripts/check-examples.sh
```

## Install in an application

Use a Git checkout of the package. If you extracted a source archive, create a local revision in that directory first.

```sh
git init -b main
git add -- src package.blood package.lock LICENSE
git commit -m "Import blood-http-quota 0.1.0"
```

From your application's root, use the absolute path to that checkout. Use a path without spaces.

```sh
lib=/absolute/path/to/blood-http-quota
blood pkg add "file://$lib" --name=httpquota --rev="$(git -C "$lib" rev-parse HEAD)"
blood check --frozen
```

For a shared project, pin a Git URL and revision available to every contributor. Commit `package.blood` and `package.lock` together.

## Try the package

Save this test as `workers_tests.blood` in the source directory of a package named `examples`. Change the namespace if your package has a different name. Run `blood test --engine native --frozen`.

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

## Build the documentation

Use Node.js 24, npm, and Info-ZIP. From the repository root, run these commands and open [the local site](http://127.0.0.1:4183).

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
