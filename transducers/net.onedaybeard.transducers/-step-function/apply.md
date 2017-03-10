[transducers](../../index.md) / [net.onedaybeard.transducers](../index.md) / [StepFunction](index.md) / [apply](.)

# apply

`abstract fun apply(result: R, input: T, reduced: `[`AtomicBoolean`](http://docs.oracle.com/javase/6/docs/api/java/util/concurrent/atomic/AtomicBoolean.html)`): R` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/Transducers.kt)

Applies the reducing function to the current result and
the new input, returning a new result.

A reducing function can indicate that no more input
should be processed by setting the value of reduced to
true. This causes the reduction process to complete,
returning the most recent result.

### Parameters

`result` - The current result value

`input` - New input to process

`reduced` - A boolean value which can be set to true
    to stop the reduction process

**Return**
A new result value

