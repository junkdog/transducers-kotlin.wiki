[transducers](../index.md) / [net.onedaybeard.transducers](index.md) / [transduce](.)

# transduce

`fun <R, A, B> transduce(xf: `[`Transducer`](-transducer/index.md)`<A, B>, rf: `[`ReducingFunction`](-reducing-function/index.md)`<R, A>, input: Iterable<B>): R` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/Transducers.kt)

Reduces input using transformed reducing function. Transforms reducing function by applying
transducer. Reducing function must implement zero-arity apply that returns initial result
to start reducing process.

### Parameters

`xf` - a transducer (or composed transducers) that transforms the reducing function

`rf` - a reducing function

`input` - the input to reduce

`R` - return type

`A` - type of input expected by reducing function

`B` - type of input and type accepted by reducing function returned by transducer

**Return**
result of reducing transformed input

`fun <R, A, B> transduce(xf: `[`Transducer`](-transducer/index.md)`<A, B>, rf: `[`StepFunction`](-step-function/index.md)`<R, A>, init: R, input: Iterable<B>): R` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/Transducers.kt)

Reduces input using transformed reducing function. Transforms reducing function by applying
transducer. Step function is converted to reducing function if necessary. Accepts initial value
for reducing process as argument.

### Parameters

`xf` - a transducer (or composed transducers) that transforms the reducing function

`rf` - a reducing function

`init` - an initial value to start reducing process

`input` - the input to reduce

`R` - return type

`A` - type expected by reducing function

`B` - type of input and type accepted by reducing function returned by transducer

**Return**
result of reducing transformed input

`fun <R, A, B> transduce(xf: `[`Transducer`](-transducer/index.md)`<A, B>, rf: `[`StepFunction`](-step-function/index.md)`<R, A>, init: R, input: Sequence<B>): R` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/Transducers.kt)
`fun <R, A, B> transduce(xf: `[`Transducer`](-transducer/index.md)`<A, B>, rf: (R, A) -> R, init: R, input: Iterable<B>): R` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/Transducers.kt)
`fun <R, A, B> transduce(xf: `[`Transducer`](-transducer/index.md)`<A, B>, rf: (R, A) -> R, init: R, input: Sequence<B>): R` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/Transducers.kt)