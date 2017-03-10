[transducers](../index.md) / [net.onedaybeard.transducers](index.md) / [dropWhile](.)

# dropWhile

`fun <A> dropWhile(p: (A) -> Boolean): `[`Transducer`](-transducer/index.md)`<A, A>` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/Transducers.kt)

Creates a transducer that transforms a reducing function such that
it skips inputs as long as the provided predicate returns true.
Once the predicate returns false, the rest of the inputs are
processed.

### Parameters

`p` - a predicate used to test inputs

**Parameters**

**Return**
a new transducer

