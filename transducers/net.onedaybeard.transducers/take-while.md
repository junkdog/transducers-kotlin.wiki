[transducers](../index.md) / [net.onedaybeard.transducers](index.md) / [takeWhile](.)

# takeWhile

`fun <A> takeWhile(p: (A) -> Boolean): `[`Transducer`](-transducer/index.md)`<A, A>` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/Transducers.kt)

Creates a transducer that transforms a reducing function such that
it processes inputs as long as the provided predicate returns true.
If the predicate returns false, the reducing process stops.

### Parameters

`p` - a predicate used to test inputs

`A` - input type of input and output reducing functions

**Return**
a new transducer

