[transducers](../../index.md) / [net.onedaybeard.transducers](../index.md) / [ReducingFunction](.)

# ReducingFunction

`interface ReducingFunction<R, in T> : `[`StepFunction`](../-step-function/index.md)`<R, T>` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/Transducers.kt)

A complete reducing function. Extends a single reducing step
function and adds a zero-arity function for initializing a new
result and a single-arity function for processing the final
result after the reduction process has completed.

### Parameters

`R` - Type of first argument and return value

`T` - Type of input to reduce

### Functions

| Name | Summary |
|---|---|
| [apply](apply.md) | `open fun apply(): R`<br>Returns a newly initialized result.`open fun apply(result: R): R`<br>Completes processing of a final result. |

### Inheritors

| Name | Summary |
|---|---|
| [ReducingFunctionOn](../-reducing-function-on/index.md) | `abstract class ReducingFunctionOn<R, in A, in B> : ReducingFunction<R, B>`<br>Abstract base class for implementing a reducing function that chains to
another reducing function. Zero-arity and single-arity overloads of apply
delegate to the chained reducing function. Derived classes must implement
the three-arity overload of apply, and may implement either of the other
two overloads as required. |
