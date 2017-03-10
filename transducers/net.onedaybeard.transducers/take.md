[transducers](../index.md) / [net.onedaybeard.transducers](index.md) / [take](.)

# take

`fun <A> take(n: Int): `[`Transducer`](-transducer/index.md)`<A, A>` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/Transducers.kt)

Creates a transducer that transforms a reducing function such that
it only processes n inputs, then the reducing process stops.

### Parameters

`n` - the number of inputs to process

`A` - input type of input and output reducing functions

**Return**
a new transducer

