[transducers](../index.md) / [net.onedaybeard.transducers](index.md) / [partitionAll](.)

# partitionAll

`fun <A> partitionAll(n: Int): `[`Transducer`](-transducer/index.md)`<Iterable<A>, A>` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/Transducers.kt)

Creates a transducer that transforms a reducing function that processes
iterables of input into a reducing function that processes individual inputs
by gathering series of inputs into partitions of a given size, only forwarding
them to the next reducing function when enough inputs have been accrued. Processes
any remaining buffered inputs when the reducing process completes.

### Parameters

`n` - the size of each partition

`A` - the input type of the input and output reducing functions

**Return**
a new transducer

