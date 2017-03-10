[transducers](../index.md) / [net.onedaybeard.transducers](index.md) / [replace](.)

# replace

`fun <A> replace(smap: Map<A, A>): `[`Transducer`](-transducer/index.md)`<A, A>` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/Transducers.kt)

Creates a transducer that transforms a reducing function such that
inputs that are keys in the provided map are replaced by the corresponding
value in the map.

### Parameters

`smap` - a map of replacement values

`A` - the input type of the input and output reducing functions

**Return**
a new transducer

