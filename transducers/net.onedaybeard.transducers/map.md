[transducers](../index.md) / [net.onedaybeard.transducers](index.md) / [map](.)

# map

`fun <A, B> map(f: (B) -> A): `[`Transducer`](-transducer/index.md)`<A, B>` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/Transducers.kt)

Creates a transducer that transforms a reducing function by applying a mapping
function to each input.

### Parameters

`f` - a mapping function from one type to another (can be the same type)

`A` - input type of input reducing function

`B` - input type of output reducing function

**Return**
a new transducer

