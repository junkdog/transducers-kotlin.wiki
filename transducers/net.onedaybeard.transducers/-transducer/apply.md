[transducers](../../index.md) / [net.onedaybeard.transducers](../index.md) / [Transducer](index.md) / [apply](.)

# apply

`abstract fun <R> apply(rf: `[`ReducingFunction`](../-reducing-function/index.md)`<R, B>): `[`ReducingFunction`](../-reducing-function/index.md)`<R, C>` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/Transducers.kt)

Transforms a reducing function of B into a reducing function
of C.

### Parameters

`rf` - The input reducing function

**Parameters**

**Return**
The transformed reducing function

