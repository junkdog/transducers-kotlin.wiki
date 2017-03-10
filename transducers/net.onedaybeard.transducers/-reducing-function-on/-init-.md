[transducers](../../index.md) / [net.onedaybeard.transducers](../index.md) / [ReducingFunctionOn](index.md) / [&lt;init&gt;](.)

# &lt;init&gt;

`ReducingFunctionOn(rf: `[`ReducingFunction`](../-reducing-function/index.md)`<R, A>)`

Abstract base class for implementing a reducing function that chains to
another reducing function. Zero-arity and single-arity overloads of apply
delegate to the chained reducing function. Derived classes must implement
the three-arity overload of apply, and may implement either of the other
two overloads as required.

### Parameters

`R` - Type of first argument and return value of the reducing functions

`A` - Input type of reducing function being chained to

`B` - Input type of this reducing function