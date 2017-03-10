[transducers](../../index.md) / [net.onedaybeard.transducers](../index.md) / [Signal](.)

# Signal

`data class Signal<out A, B>` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/experimental.kt)

Conditional transducer, primarily useful for branching transducers.

**See Also**

[wires](../kotlin.-function1/wires.md)

[mux](../mux.md)

[resultGate](../result-gate.md)

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | `Signal(selector: (B) -> Boolean, xf: `[`Transducer`](../-transducer/index.md)`<A, B>)`<br>Conditional transducer, primarily useful for branching transducers. |

### Properties

| Name | Summary |
|---|---|
| [selector](selector.md) | `val selector: (B) -> Boolean` |
| [xf](xf.md) | `val xf: `[`Transducer`](../-transducer/index.md)`<A, B>` |
