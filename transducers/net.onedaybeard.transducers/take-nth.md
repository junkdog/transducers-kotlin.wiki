[transducers](../index.md) / [net.onedaybeard.transducers](index.md) / [takeNth](.)

# takeNth

`fun <A> takeNth(n: Int): `[`Transducer`](-transducer/index.md)`<A, A>` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/Transducers.kt)

Creates a transducer that transforms a reducing function such that
it processes every nth input.

### Parameters

`n` - The frequence of inputs to process (e.g., 3 processes every third input).

`A` - The input type of the input and output reducing functions

**Return**
a new transducer

