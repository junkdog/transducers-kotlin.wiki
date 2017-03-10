[transducers](../index.md) / [net.onedaybeard.transducers](index.md) / [randomSample](.)

# randomSample

`fun <A : Any> randomSample(prob: Double): `[`Transducer`](-transducer/index.md)`<A, A>` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/Transducers.kt)

Creates a transducer that transforms a reducing function such that
it has the specified probability of processing each input.

### Parameters

`prob` - the probability between expressed as a value between 0 and 1.

`A` - the input type of the input and output reducing functions

**Return**
a new transducer

