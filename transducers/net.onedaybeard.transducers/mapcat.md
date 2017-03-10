[transducers](../index.md) / [net.onedaybeard.transducers](index.md) / [mapcat](.)

# mapcat

`fun <A, B : Iterable<A>, C> mapcat(f: (C) -> B): `[`Transducer`](-transducer/index.md)`<A, C>` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/Transducers.kt)

Creates a transducer that transforms a reducing function using
a composition of map and cat.

### Parameters

`f` - a mapping function from one type to another (can be the same type)

`A` - input type of input reducing function

`B` - output type of output reducing function and iterable of input type
    of input reducing function

`C` - input type of output reducing function

**Return**
a new transducer

