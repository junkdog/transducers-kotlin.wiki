[transducers](../index.md) / [net.onedaybeard.transducers](index.md) / [mapPair](.)

# mapPair

`inline fun <B, reified K : Any, reified V : Any> mapPair(l: `[`Xf`](-xf.md)`<K, B>, r: `[`Xf`](-xf.md)`<V, B>): `[`Xf`](-xf.md)`<Pair<K, V>, B>` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/experimental.kt)

Returns a transducer creating [Pair](#)s, with values provided
via transducers [l](map-pair.md#net.onedaybeard.transducers$mapPair(net.onedaybeard.transducers.Transducer((net.onedaybeard.transducers.mapPair.K, net.onedaybeard.transducers.mapPair.B)), net.onedaybeard.transducers.Transducer((net.onedaybeard.transducers.mapPair.V, net.onedaybeard.transducers.mapPair.B)))/l) and [r](map-pair.md#net.onedaybeard.transducers$mapPair(net.onedaybeard.transducers.Transducer((net.onedaybeard.transducers.mapPair.K, net.onedaybeard.transducers.mapPair.B)), net.onedaybeard.transducers.Transducer((net.onedaybeard.transducers.mapPair.V, net.onedaybeard.transducers.mapPair.B)))/r). Each value transducer runs a full
transducible process/lifecycle per input, allowing for
more sophisticated transducers at the cost of performance.

``` kotlin
intoList(xf = mapPair(map { i: Int -> i % 2 },
                      map { i: Int -> i * 2 }),
         input = (0..5)
) assertEquals listOf(
    0 to 0,
    1 to 2,
    0 to 4,
    1 to 6,
    0 to 8,
    1 to 10)
transduce(xf = mapPair(l = map { i: Int -> i % 2 } +
                           map(Int::toString),
                       r = map { i: Int -> i * 2 }),
          rf = addToMap(),
          init = mutableMapOf<String, Int>(),
          input = (0..9)
 ) assertEquals mapOf("0" to listOf(0, 4, 8, 12, 16),
                      "1" to listOf(2, 6, 10, 14, 18))
```

**See Also**

[subduce](subduce.md)

