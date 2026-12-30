# Get started

Share an API cooldown across workers. When one request gets a 429, tell the scheduler how long to wait before it sends another request against the same budget.

## Create a test project

Install [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, curl, and a supported C compiler. Run these commands in a Bash shell. They create a temporary directory and leave your current project unchanged.

```sh
work=$(mktemp -d)
cd "$work"
git init -q
cat > package.blood <<'BLOOD'
Package {
    name: "examples"
    toolchain: "0.0.27"
    caps: []
}
BLOOD
blood pkg add https://github.com/mstuart/blood-http-quota.git --name=httpquota --rev=c8d27bdeb37025e50157b525ac733645549faf56
curl -fsSLo workers_tests.blood https://raw.githubusercontent.com/mstuart/blood-http-quota/c8d27bdeb37025e50157b525ac733645549faf56/examples/workers_tests.blood
blood check --frozen
blood test --engine native --frozen
```

Expect `passed=1` and `failed=0`. After the initial fetch, you can rerun the test with `--offline`. The test uses fixed inputs and no network services.

## One worker gets a 429

One scheduler owns a `Gate`. All workers ask it for permission to send. The first worker reports `Retry-After: 12` at second 1. This is the complete `workers_tests.blood` file you just ran.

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

If a grant arrives too early, check that both workers use the same gate and bucket ID. If a request waits too long, inspect both the reset deadline and the cooldown.

## Add the library to an existing project

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a C compiler supported by Blood. Run the following commands in the directory containing your application's `package.blood`.

```sh
blood pkg add https://github.com/mstuart/blood-http-quota.git --name=httpquota --rev=c8d27bdeb37025e50157b525ac733645549faf56
blood check --frozen
```

The first install fetches [blood-http-headers](https://github.com/mstuart/blood-http-headers) as a dependency. Neither package needs runtime capabilities. Commit `package.blood` and `package.lock` together.

## Run all examples

You can run the [example project](https://github.com/mstuart/blood-http-quota/tree/main/examples) with its own `package.blood`. Extract the example ZIP into an empty directory and run these commands there. Git needs access to GitHub for the first install.

<!-- examples -->

```sh
git init -q
blood pkg lock
blood check --frozen
blood test --engine native --frozen
```

Expect `passed=5` and `failed=0`. Once the dependencies are cached, rerun the tests with `blood test --engine native --frozen --offline`.

## Explore the source

<!-- download -->

See the [guide](guide.md) for more cases and the [API reference](api.md) for signatures and error handling.
