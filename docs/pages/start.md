# Get started

Coordinate API request budgets and Retry-After cooldowns in Blood across endpoint and account limits.

<!-- download -->

## Verify your checkout

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a supported C compiler. Extract the source archive and run these commands in the library directory.

```sh
blood pkg fetch
blood check --frozen
blood test --engine native --frozen
bash scripts/check-examples.sh
```

The script uses a temporary application and a fresh package cache. Allow Git access to fetch any dependencies. The examples use local fixtures.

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

Read the [guide](guide.md) for more examples and the [API reference](api.md) for signatures.
