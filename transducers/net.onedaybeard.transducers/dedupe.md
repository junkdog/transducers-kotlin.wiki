[transducers](../index.md) / [net.onedaybeard.transducers](index.md) / [dedupe](.)

# dedupe

`fun <A : Any> dedupe(): `[`Transducer`](-transducer/index.md)`<A, A>` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/Transducers.kt)

Creates a transducer that transforms a reducing function such that
consecutive identical input values are removed, only a single value
is processed.

### Parameters

`A` - the input type of the input and output reducing functions

**Return**
a new transducer

