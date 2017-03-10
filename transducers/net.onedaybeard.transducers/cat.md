[transducers](../index.md) / [net.onedaybeard.transducers](index.md) / [cat](.)

# cat

`fun <A> cat(): `[`Transducer`](-transducer/index.md)`<A, Iterable<A>>` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/Transducers.kt)

Creates a transducer that transforms a reducing function by accepting
an iterable of the expected input type and reducing it

### Parameters

`A` - input type of input reducing function

`B` - input type of output reducing function

**Return**
a new transducer

