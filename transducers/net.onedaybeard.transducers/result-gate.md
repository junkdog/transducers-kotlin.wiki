[transducers](../index.md) / [net.onedaybeard.transducers](index.md) / [resultGate](.)

# resultGate

`fun <A> resultGate(count: Int): `[`Transducer`](-transducer/index.md)`<A, A>` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/experimental.kt)

Returns a transducer ensuring *completion* is calculated once, used
by [branch](branch.md)ing/[mux](mux.md)ing transducers.

