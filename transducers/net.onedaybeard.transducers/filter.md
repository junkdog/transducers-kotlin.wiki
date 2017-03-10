[transducers](../index.md) / [net.onedaybeard.transducers](index.md) / [filter](.)

# filter

`fun <A> filter(p: (A) -> Boolean): `[`Transducer`](-transducer/index.md)`<A, A>` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/Transducers.kt)

Creates a transducer that transforms a reducing function by applying a
predicate to each input and processing only those inputs for which the
predicate is true.

### Parameters

`p` - a predicate function

`A` - input type of input and output reducing functions

**Return**
a new transducer

