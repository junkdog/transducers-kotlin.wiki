[transducers](../index.md) / [net.onedaybeard.transducers](index.md) / [keep](.)

# keep

`fun <A : Any> keep(f: (A) -> A?): `[`Transducer`](-transducer/index.md)`<A, A>` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/Transducers.kt)

Creates a transducer that transforms a reducing function by applying a
function to each input and processing the resulting value, ignoring values
that are null.

### Parameters

`f` - a function for processing inputs

`A` - the input type of the input and output reducing functions

**Return**
a new transducer

