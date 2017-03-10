[transducers](../index.md) / [net.onedaybeard.transducers](index.md) / [mux](.)

# mux

`fun <A, B> mux(vararg xfs: `[`Signal`](-signal/index.md)`<A, B>, promiscuous: Boolean = false): `[`Transducer`](-transducer/index.md)`<A, B>` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/experimental.kt)

Returns a multiplexing transducer, routing input through different
transducers. Transducer route is selected based on the outcome of
[Signal.selector](-signal/selector.md), evaluated in sequential order. Unmatched input
are discarded.

Per default, each input is associated with at most *one* transducer
route. If [promiscuous](mux.md#net.onedaybeard.transducers$mux(kotlin.Array((net.onedaybeard.transducers.Signal((net.onedaybeard.transducers.mux.A, net.onedaybeard.transducers.mux.B)))), kotlin.Boolean)/promiscuous) is `true`, input passes through every
matching transducer.

When all input has been exhausted, each route processes the final
result. Subsequent transducers are [guarded](result-gate.md) against
multiple invocations of `ReducingFunction::apply(result)`.

```
      <A,B>         <B,C>           (<B,C>)          <C,D>
                                   +-------+
                               +-->+ Xf 3a +---+
                               |   +-------+   |
                               |               |
    +-------+     +-------+    |   +-------+   |   +-------+
    | Xf 1  +---->+  mux  +------->+ Xf 3b +------>+ Xf 4  |
    +-------+     +-------+    |   +-------+   |   +-------+
                               |               |
                               |   +-------+   |
                               +-->+ Xf 3c +---+
                                   +-------+
```

Depicted transducers `3a`, `3b` and `3c` may be composed of one or more
transducers, and can produce zero or many outputs per input value.
Transducer signature is the same for each route, as given by mux.

``` kotlin
intoList(xf = mux(isEven@ // labels only for readability
                  { i: Int -> i % 2 == 0 }
                          wires map { i: Int -> i * 100 } +
                                filter { it != 400 },
                  leetify@
                  { i: Int -> i == 3 }
                          wires map { _: Int -> 1337 } +
                                collect() + // releases on final result
                                cat()),
         input = (0..9)
) assertEquals listOf(0, 200, 600, 800, 1337)
```

``` kotlin
// promiscuous = true: input goes through all applicable transducers
intoList(xf = mux({ i: Int -> i % 1 == 0 }
                          wires map { i: Int -> i / 2 } +
                                distinct(),
                  { i: Int -> i % 2 == 0 }
                          wires map { it },
                  { i: Int -> i % 3 == 0 }
                          wires map { i: Int -> i * 100 } +
                                copy(),
                  promiscuous = true),
         input = (0..6)
) assertEquals listOf(0, 0, 0, 0,     // input: 0
                                      // input: 1
                      1, 2,           // input: 2
                      300, 300,       // input: 3
                      2, 4,           // input: 4
                                      // input: 5
                      3, 6, 600, 600) // input: 6
```

