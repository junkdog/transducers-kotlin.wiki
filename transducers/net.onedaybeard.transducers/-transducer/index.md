[transducers](../../index.md) / [net.onedaybeard.transducers](../index.md) / [Transducer](.)

# Transducer

`interface Transducer<out B, C>` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/Transducers.kt)

A Transducer transforms a reducing function of one type into a
reducing function of another (possibly the same) type, applying
mapping, filtering, flattening, etc. logic as desired.

### Parameters

`B` - The type of data processed by an input process

`C` - The type of data processed by the transduced process

### Functions

| Name | Summary |
|---|---|
| [apply](apply.md) | `abstract fun <R> apply(rf: `[`ReducingFunction`](../-reducing-function/index.md)`<R, B>): `[`ReducingFunction`](../-reducing-function/index.md)`<R, C>`<br>Transforms a reducing function of B into a reducing function
of C. |
| [comp](comp.md) | `open fun <A> comp(right: Transducer<A, in B>): Transducer<A, C>`<br>Composes a transducer with another transducer, yielding
a new transducer. |

### Extension Functions

| Name | Summary |
|---|---|
| [plus](../plus.md) | `operator fun <A, B, C> Transducer<B, C>.plus(right: Transducer<A, in B>): Transducer<A, C>` |
