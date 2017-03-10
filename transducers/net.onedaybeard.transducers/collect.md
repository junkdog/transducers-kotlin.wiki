[transducers](../index.md) / [net.onedaybeard.transducers](index.md) / [collect](.)

# collect

`fun <A> collect(collector: () -> MutableCollection<A> = { mutableListOf<A>() }, sort: (A, A) -> Int): `[`Xf`](-xf.md)`<Iterable<A>, A>` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/experimental.kt)

Returns a transducer consuming all input, and then releases the
input as an [Iterable](#) collection.

The transducer collects into a list by default, can be changed by
supplying another [collector](collect.md#net.onedaybeard.transducers$collect(kotlin.Function0((kotlin.collections.MutableCollection((net.onedaybeard.transducers.collect.A)))), kotlin.Function2((net.onedaybeard.transducers.collect.A, , kotlin.Int)))/collector). [collector](collect.md#net.onedaybeard.transducers$collect(kotlin.Function0((kotlin.collections.MutableCollection((net.onedaybeard.transducers.collect.A)))), kotlin.Function2((net.onedaybeard.transducers.collect.A, , kotlin.Int)))/collector) is reset after producing the
final result.

[sort](collect.md#net.onedaybeard.transducers$collect(kotlin.Function0((kotlin.collections.MutableCollection((net.onedaybeard.transducers.collect.A)))), kotlin.Function2((net.onedaybeard.transducers.collect.A, , kotlin.Int)))/sort) may change the type of underlying collection. This implies allocation.

``` kotlin
// using collect for sorting input
transduce(xf = map { i: Int -> i / 3 } +
               distinct() +
               collect(sort = { a, b -> a.compareTo(b) * -1 }),
          rf = { _, input -> input.toList() },
          init = listOf<Int>(),
          input = (0..20)
) assertEquals listOf(6, 5, 4, 3, 2, 1, 0)
```

``` kotlin
// collecting into a set, releasing sorted input
transduce(xf = map { i: Int -> i / 3 } +
               collect(sort = { a, b -> a.compareTo(b) * -1 },
                       collector = { mutableSetOf<Int>() }),
          rf = { _, input -> input.toList() },
          init = listOf<Int>(),
          input = (0..20)
) assertEquals listOf(6, 5, 4, 3, 2, 1, 0)
```

`fun <A> collect(collector: () -> MutableCollection<A> = { mutableListOf<A>() }, sort: `[`Comparator`](http://docs.oracle.com/javase/6/docs/api/java/util/Comparator.html)`<A>? = null): `[`Transducer`](-transducer/index.md)`<Iterable<A>, A>` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/experimental.kt)

Returns a transducer consuming all input, before releasing the
accumulated input as an [Iterable](#) collection.

The transducer collects into a list by default; this can be changed by
supplying another [collector](collect.md#net.onedaybeard.transducers$collect(kotlin.Function0((kotlin.collections.MutableCollection((net.onedaybeard.transducers.collect.A)))), java.util.Comparator((net.onedaybeard.transducers.collect.A)))/collector). [collector](collect.md#net.onedaybeard.transducers$collect(kotlin.Function0((kotlin.collections.MutableCollection((net.onedaybeard.transducers.collect.A)))), java.util.Comparator((net.onedaybeard.transducers.collect.A)))/collector) is reset after producing the
final result.

[sort](collect.md#net.onedaybeard.transducers$collect(kotlin.Function0((kotlin.collections.MutableCollection((net.onedaybeard.transducers.collect.A)))), java.util.Comparator((net.onedaybeard.transducers.collect.A)))/sort) may change the type of underlying collection. This implies allocation.

