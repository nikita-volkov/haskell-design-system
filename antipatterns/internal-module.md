# Anti-pattern: Internal Module

## Symptom

A package exposes an `Internal` (or `Internals`, `Foo.Internal`) module: a public module whose documentation disclaims semantic versioning, warning that its contents may change in any way between minor versions.

## Problem

Semantic versioning exists so dependents can trust version ranges instead of pinning exact versions. An `Internal` module is exported — anyone can import and depend on it — while explicitly exempting itself from that contract. This is a lie of omission: the module is public in every way that matters (it compiles against, it ships in the package, other packages do depend on it) except the one way that matters most.

The pattern also spreads by imitation: authors copy the convention from packages like `text`, `bytestring`, or `containers` without reconsidering whether their own API needs it, normalizing an ecosystem where "internal" dependencies routinely break dependents between minor versions, and maintainers quietly avoid changes to preserve stability they never promised.

The urge to expose internals in the first place is usually a symptom of poor decomposition: functionality that a few consumers genuinely need was never isolated into its own component.

## Resolution

- Do not create `Internal` modules. A module is either public and covered by PVP, or it is not exported at all.
- If outside consumers genuinely need the functionality, extract it into its own independently-versioned package (e.g. a `bit-queue` package pulled out of a queue implementation's internals) rather than exposing it as a PVP-exempt escape hatch.
- If nothing outside the package needs it, keep it unexported.

## See Also

- [Exports](../conventions/exports.md)
- [Internal Convention is a Mistake](https://nikita-volkov.github.io/internal-convention-is-a-mistake/)
