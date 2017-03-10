[transducers](../../index.md) / [net.onedaybeard.transducers](../index.md) / [ReducingFunctionOn](.)

# ReducingFunctionOn

`abstract class ReducingFunctionOn<R, in A, in B> : `[`ReducingFunction`](../-reducing-function/index.md)`<R, B>` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/Transducers.kt)

Abstract base class for implementing a reducing function that chains to
another reducing function. Zero-arity and single-arity overloads of apply
delegate to the chained reducing function. Derived classes must implement
the three-arity overload of apply, and may implement either of the other
two overloads as required.

### Parameters

`R` - Type of first argument and return value of the reducing functions

`A` - Input type of reducing function being chained to

`B` - Input type of this reducing function

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | `ReducingFunctionOn(rf: `[`ReducingFunction`](../-reducing-function/index.md)`<R, A>)`<br>Abstract base class for implementing a reducing function that chains to
another reducing function. Zero-arity and single-arity overloads of apply
delegate to the chained reducing function. Derived classes must implement
the three-arity overload of apply, and may implement either of the other
two overloads as required. |

### Properties

| Name | Summary |
|---|---|
| [rf](rf.md) | `val rf: `[`ReducingFunction`](../-reducing-function/index.md)`<R, A>` |

### Functions

| Name | Summary |
|---|---|
| [apply](apply.md) | `open fun apply(): R`<br>Returns a newly initialized result.`open fun apply(result: R): R`<br>Completes processing of a final result. |
