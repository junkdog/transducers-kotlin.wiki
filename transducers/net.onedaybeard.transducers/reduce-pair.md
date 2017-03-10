[transducers](../index.md) / [net.onedaybeard.transducers](index.md) / [reducePair](.)

# reducePair

`fun <R, F, T> reducePair(f: `[`ReducingFunction`](-reducing-function/index.md)`<R, Pair<F, T>>, result: R, input: Pair<F, Iterable<T>>, reduced: `[`AtomicBoolean`](http://docs.oracle.com/javase/6/docs/api/java/util/concurrent/atomic/AtomicBoolean.html)` = AtomicBoolean()): R` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/experimental.kt)

Applies given reducing function to current result and each T in input, using
the result returned from each reduction step as input to the next step. Returns
final result.

### Parameters

`f` - a reducing function

`result` - an initial result value

`input` - the input to process

`reduced` - a boolean flag that can be set to indicate that the reducing process
    should stop, even though there is still input to process

**Parameters**

**Parameters**

**Return**
the final reduced result

