[transducers](../index.md) / [net.onedaybeard.transducers](index.md) / [partitionBy](.)

# partitionBy

`fun <A, P> partitionBy(f: (A) -> P): `[`Transducer`](-transducer/index.md)`<Iterable<A>, A>` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/Transducers.kt)

Creates a transducer that transforms a reducing function that processes
iterables of input into a reducing function that processes individual inputs
by gathering series of inputs for which the provided partitioning function returns
the same value, only forwarding them to the next reducing function when the value
the partitioning function returns for a given input is different from the value
returned for the previous input.

### Parameters

`f` - the partitioning function

`A` - the input type of the input and output reducing functions

`P` - the type returned by the partitioning function

**Return**
a new transducer

