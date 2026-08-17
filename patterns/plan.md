# Pattern: Plan

## Intent

An opaque parameterized type whose values are built by constructors, adapted by a lawful transformation algebra, do nothing on their own, and are discharged by one or more functions that compile them into a primitive, non-composable form for outside use.

A Plan separates **building** from **running**. The algebra is the only way in; the discharge is the only way out.

The pattern is neutral on variance (covariant, contravariant, and profunctorial Plans are all Plans) and neutral on effects (a Plan may describe pure serialization or effectful IO).

## When to Use

Use when all of the following hold:

- The type is **opaque** — constructors and fields are not exported.
- Values are built by **constructor functions** and adapted by an **algebra** of at least unary transformations (`Functor`, `Contravariant`, `Profunctor`, `Filterable`).
- A built value is **inert** — holding one causes nothing to happen.
- At least one **discharge function** compiles a built value into a primitive form that has no algebra of its own (a raw function, an IO action, a wire payload).

Do not use for:

- Records with no algebra and no discharge — those are plain data.
- Types whose values are directly usable without a discharge step.
- A *system* of Plans, where one Plan is consumed by the next — that is a [DSL](../antipatterns/delayed-dsl.md), not a Plan.

## Membership Tests

A type is a Plan if and only if it satisfies all four:

1. **Opaque** — MUST NOT export constructors or fields. A public field is a fourth door that voids the contract: it lets callers read and reassemble state that the algebra and discharge were meant to mediate.
2. **Algebraic** — MUST provide at least a lawful unary transformation instance.
3. **Inert** — a value MUST do nothing until discharged.
4. **Dischargeable** — MUST provide at least one function compiling it into a non-composable primitive form.

Two properties are permitted but NOT required:

- **Binary composition.** `Applicative`, `Monad`, `Monoid` and `Divisible` are common but optional. A type whose only algebra is `fmap`/`dimap` is still a Plan.
- **Multiple discharges.** One built value MAY compile to several targets (serial versus pipelined execution, prepared versus unprepared statements). Multiple interpretations of one description are a feature of the pattern, not an overload to be collapsed.

## Example

`Hasql.Encoders` exposes Plans at four levels:

| Type | Algebra | Role |
| --- | --- | --- |
| `Params a` | `Contravariant`, `Divisible`, `Monoid` | a parameters product |
| `Composite a` | `Contravariant`, `Divisible`, `Monoid` | a row/composite type |
| `Array a` | `Contravariant` only | a multidimensional array |
| `Value a` | `Contravariant` | a single PostgreSQL value |

```haskell
-- Built by constructors and combinators, never by data constructors.
encoder :: Encoders.Params (Int64, [Text])
encoder =
  (fst >$< Encoders.param (Encoders.nonNullable Encoders.int8))
    <> (snd >$< Encoders.param (Encoders.nonNullable textArray))
  where
    textArray =
      Encoders.array
        (Encoders.dimension foldl' (Encoders.element (Encoders.nonNullable Encoders.text)))
```

`Array` illustrates that binary composition is optional: there is no way to combine two `Array` values, yet it is a Plan by every other test. Nothing in the snippet above encodes anything — the value is inert until the library discharges it into a serializer.

Discharge MAY be internal. `Hasql.Encoders` exports no discharge at all; a `Params` is compiled when handed to a `Statement`. The public surface of a Plan is often construction only, with the discharge reserved to the library that consumes it.

## Relation to DSL

A **DSL is a system of Plans**, one consumed by the next. `Hasql.Encoders` is a DSL: `Value` feeds `Array` and `Composite`, which feed `Params`, which feeds `Statement`. Each level is a Plan; the assembled system is the language.

A single Plan is never a DSL. It has a construction/interpretation seam but no grammar — nobody writes a program in a `Value`.

## Naming

Name the type after its subject, never after the pattern.

Good:

- `Params`, `Value`, `Session`, `Statement`

Avoid:

- `ParamsPlan` — the suffix names the pattern, not the subject.
- `ParamsBuilder`, `ParamsDSL` — same fault, and `DSL` overstates a lone Plan.

Namespaces:

- When several Plans form a DSL, name the namespace after the **language**: `Hasql.Encoders`, `Hasql.Decoders`.
- When Plans are grouped but form no system, name the namespace `Plans`: `Hasql.Plans.Statement`.
- MUST NOT name a namespace after the members' kind when those members do form a system — that is the misclassification [Delayed DSL](../antipatterns/delayed-dsl.md) warns about.

Discharge functions follow the `to<Target>` convention from [Naming](../conventions/naming.md). Do not mandate a single `run` or `compile` name: a Plan with two discharges needs them distinguished by target, which `to<Target>` already does.

```haskell
toSerialIO :: Roundtrip context a -> Connection -> IO (Either (Error context) a)
toPipelineIO :: Roundtrip context a -> context -> Connection -> IO (Either (Error context) a)
```

## See Also

- [Delayed DSL](../antipatterns/delayed-dsl.md) — when a system of Plans has grown into a language
- [Domain Language](domain-language.md) — a closed vocabulary with a partial grammar, built and read rather than discharged
- [Execution Capability](execution-capability.md) — type classes that let a Plan be discharged in multiple execution contexts
- [Naming](../conventions/naming.md) — the `to`/`from` convention used by discharges
