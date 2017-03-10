[transducers](../index.md) / [net.onedaybeard.transducers](index.md) / [drop](.)

# drop

`fun <A> drop(n: Int): `[`Transducer`](-transducer/index.md)`<A, A>` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/Transducers.kt)

Creates a transducer that transforms a reducing function such that
it skips n inputs, then processes the rest of the inputs.

### Parameters

`n` - the number of inputs to skip

`A` - input type of input and output reducing functionsi

**Return**
a new transducer

