[transducers](../index.md) / [net.onedaybeard.transducers](index.md) / [pairCat](.)

# pairCat

`fun <F, A> pairCat(): `[`Xf`](-xf.md)`<Pair<F, A>, Pair<F, Iterable<A>>>` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/experimental.kt)

Returns a transducer concatenating pairs of `Pair<A, Iterable<B>>` into
`Pair<A, B>`.

