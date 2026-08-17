# Anti-pattern: Delayed DSL

## Symptom

A module provides a complete embedded language — syntax, combinators, and a clear interpreter — but is labeled a [Domain Language](../patterns/domain-language.md) or [Intermediate Representation](../patterns/intermediate-representation.md) to avoid the heavier term.

## Problem

Those patterns imply a partial or evolving grammar. A full DSL has stronger obligations: a coherent syntax, evaluation semantics, and usually a clear boundary between construction and interpretation. The lighter name understates the commitment.

## Resolution

- If consumers write whole programs and there is a `runX` or `interpret` function, call it a DSL.
- Reserve Domain Language / Intermediate Representation for modules with a partial grammar or no central interpreter.

## Lower Bound

The construction/interpretation boundary alone does not make a DSL. A single opaque type that is built by combinators, is inert, and is discharged into a primitive form is a [Plan](../patterns/plan.md) — it has the seam but no grammar, and nobody writes a program in it.

A DSL is a **system of Plans**, one consumed by the next. Apply the heavier term to the system, not to its members.

- One Plan (`Hasql.Encoders.Value`) — a Plan.
- A system of Plans (`Hasql.Encoders`, where `Value` feeds `Array` feeds `Params`) — a DSL.

Naming a namespace after the members' kind when those members do form a system is the same understatement, in the opposite direction: it labels a language as a bag of parts.

## See Also

- [Plan](../patterns/plan.md)
- [Domain Language](../patterns/domain-language.md)
- [Intermediate Representation](../patterns/intermediate-representation.md)
