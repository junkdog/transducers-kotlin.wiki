[transducers](../index.md) / [net.onedaybeard.transducers](index.md) / [branch](.)

# branch

`fun <A, B> branch(test: (B) -> Boolean, xfTrue: `[`Transducer`](-transducer/index.md)`<A, B>, xfFalse: `[`Transducer`](-transducer/index.md)`<A, B>): `[`Transducer`](-transducer/index.md)`<A, B>` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/experimental.kt)

Returns a branching transducer, routing each input through
either [xfTrue](branch.md#net.onedaybeard.transducers$branch(kotlin.Function1((net.onedaybeard.transducers.branch.B, kotlin.Boolean)), net.onedaybeard.transducers.Transducer((net.onedaybeard.transducers.branch.A, net.onedaybeard.transducers.branch.B)), net.onedaybeard.transducers.Transducer((net.onedaybeard.transducers.branch.A, net.onedaybeard.transducers.branch.B)))/xfTrue) or [xfFalse](branch.md#net.onedaybeard.transducers$branch(kotlin.Function1((net.onedaybeard.transducers.branch.B, kotlin.Boolean)), net.onedaybeard.transducers.Transducer((net.onedaybeard.transducers.branch.A, net.onedaybeard.transducers.branch.B)), net.onedaybeard.transducers.Transducer((net.onedaybeard.transducers.branch.A, net.onedaybeard.transducers.branch.B)))/xfFalse), depending on the value returned
by [test](branch.md#net.onedaybeard.transducers$branch(kotlin.Function1((net.onedaybeard.transducers.branch.B, kotlin.Boolean)), net.onedaybeard.transducers.Transducer((net.onedaybeard.transducers.branch.A, net.onedaybeard.transducers.branch.B)), net.onedaybeard.transducers.Transducer((net.onedaybeard.transducers.branch.A, net.onedaybeard.transducers.branch.B)))/test).

``` kotlin
intoList(xf = branch(test = { it % 4 == 0 },
                     xfTrue  = map { i: Int -> i * 100 },
                     xfFalse = map { i: Int -> i / 4 } +
                               distinct() +
                               map(Int::toString)),
         input = (1..9)
) assertEquals listOf("0", 400, "1", 800, "2")
```

**See Also**

[mux](mux.md)

