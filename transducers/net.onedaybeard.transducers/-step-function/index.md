[transducers](../../index.md) / [net.onedaybeard.transducers](../index.md) / [StepFunction](.)

# StepFunction

`interface StepFunction<R, in T>` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/Transducers.kt)

A reducing step function.

### Parameters

`R` - Type of first argument and return value

`T` - Type of input to reduce

### Functions

| Name | Summary |
|---|---|
| [apply](apply.md) | `abstract fun apply(result: R, input: T, reduced: `[`AtomicBoolean`](http://docs.oracle.com/javase/6/docs/api/java/util/concurrent/atomic/AtomicBoolean.html)`): R`<br>Applies the reducing function to the current result and
the new input, returning a new result. |

### Inheritors

| Name | Summary |
|---|---|
| [ReducingFunction](../-reducing-function/index.md) | `interface ReducingFunction<R, in T> : StepFunction<R, T>`<br>A complete reducing function. Extends a single reducing step
function and adds a zero-arity function for initializing a new
result and a single-arity function for processing the final
result after the reduction process has completed. |
