[transducers](../index.md) / [net.onedaybeard.transducers](index.md) / [subducing](.)

# subducing

`inline fun <reified A : Any, B> subducing(xf: `[`Xf`](-xf.md)`<A, B>): `[`Rf`](-rf.md)`<A, B>` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/experimental.kt)

Returns a specialized [ReducingFunction](-reducing-function/index.md) for [xf](subducing.md#net.onedaybeard.transducers$subducing(net.onedaybeard.transducers.Transducer((net.onedaybeard.transducers.subducing.A, net.onedaybeard.transducers.subducing.B)))/xf), treating each
input as a full transducible process - invoking each of the
three [ReducingFunction.apply](-reducing-function/apply.md) functions once.

An initial result is computed based on the type of [A](#).

**See Also**

[subduce](subduce.md)

`inline fun <reified A : Any, B> subducing(xf: `[`Xf`](-xf.md)`<A, B>, crossinline init: () -> A): `[`Rf`](-rf.md)`<A, B>` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/experimental.kt)

Returns a specialized [ReducingFunction](-reducing-function/index.md), treating each
input as a full transducible process - invoking each of the
three [ReducingFunction.apply](-reducing-function/apply.md) functions once.

Initial result supplied by [init](subducing.md#net.onedaybeard.transducers$subducing(net.onedaybeard.transducers.Transducer((net.onedaybeard.transducers.subducing.A, net.onedaybeard.transducers.subducing.B)), kotlin.Function0((net.onedaybeard.transducers.subducing.A)))/init), invoked once during
initialization.

