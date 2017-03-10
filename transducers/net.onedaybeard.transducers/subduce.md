[transducers](../index.md) / [net.onedaybeard.transducers](index.md) / [subduce](.)

# subduce

`inline fun <reified A : Any, B> subduce(rf: `[`ReducingFunction`](-reducing-function/index.md)`<A, B>, input: B, reduced: `[`AtomicBoolean`](http://docs.oracle.com/javase/6/docs/api/java/util/concurrent/atomic/AtomicBoolean.html)` = AtomicBoolean()): A` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/experimental.kt)

Performs a full transduction on a single input. Typically,
used in conjunction with subduce. Useful for construction
of pairs, tuples and similar data structures - using
separate transducers per field.

**See Also**

[subducing](subducing.md)

