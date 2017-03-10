[transducers](../index.md) / [net.onedaybeard.transducers](.)

## Package net.onedaybeard.transducers

### Types

| Name | Summary |
|---|---|
| [Dummy](-dummy/index.md) | `class Dummy` |
| [ExperimentalTransducersTest](-experimental-transducers-test/index.md) | `class ExperimentalTransducersTest` |
| [ReducingFunction](-reducing-function/index.md) | `interface ReducingFunction<R, in T> : `[`StepFunction`](-step-function/index.md)`<R, T>`<br>A complete reducing function. Extends a single reducing step
function and adds a zero-arity function for initializing a new
result and a single-arity function for processing the final
result after the reduction process has completed. |
| [ReducingFunctionOn](-reducing-function-on/index.md) | `abstract class ReducingFunctionOn<R, in A, in B> : `[`ReducingFunction`](-reducing-function/index.md)`<R, B>`<br>Abstract base class for implementing a reducing function that chains to
another reducing function. Zero-arity and single-arity overloads of apply
delegate to the chained reducing function. Derived classes must implement
the three-arity overload of apply, and may implement either of the other
two overloads as required. |
| [Signal](-signal/index.md) | `data class Signal<out A, B>`<br>Conditional transducer, primarily useful for branching transducers. |
| [StepFunction](-step-function/index.md) | `interface StepFunction<R, in T>`<br>A reducing step function. |
| [Transducer](-transducer/index.md) | `interface Transducer<out B, C>`<br>A Transducer transforms a reducing function of one type into a
reducing function of another (possibly the same) type, applying
mapping, filtering, flattening, etc. logic as desired. |
| [TransducersTest](-transducers-test/index.md) | `class TransducersTest` |

### Type Aliases

| Name | Summary |
|---|---|
| [Rf](-rf.md) | `typealias Rf<R, A> = `[`ReducingFunction`](-reducing-function/index.md)`<R, A>` |
| [RfOn](-rf-on.md) | `typealias RfOn<R, A, B> = `[`ReducingFunctionOn`](-reducing-function-on/index.md)`<R, A, B>` |
| [Xf](-xf.md) | `typealias Xf<A, B> = `[`Transducer`](-transducer/index.md)`<A, B>` |

### Extensions for External Classes

| Name | Summary |
|---|---|
| [kotlin.Function1](kotlin.-function1/index.md) |  |
| [kotlin.collections.MutableList](kotlin.collections.-mutable-list/index.md) |  |
| [kotlin.collections.MutableSet](kotlin.collections.-mutable-set/index.md) |  |

### Functions

| Name | Summary |
|---|---|
| [assertCompletionSanity](assert-completion-sanity.md) | `fun <A> assertCompletionSanity(tag: String = "", resettable: Boolean = false): `[`Xf`](-xf.md)`<A, A>` |
| [assertEquals](assert-equals.md) | `infix fun <T> T.assertEquals(expected: T): <ERROR CLASS>` |
| [branch](branch.md) | `fun <A, B> branch(test: (B) -> Boolean, xfTrue: `[`Transducer`](-transducer/index.md)`<A, B>, xfFalse: `[`Transducer`](-transducer/index.md)`<A, B>): `[`Transducer`](-transducer/index.md)`<A, B>`<br>Returns a branching transducer, routing each input through
either [xfTrue](branch.md#net.onedaybeard.transducers$branch(kotlin.Function1((net.onedaybeard.transducers.branch.B, kotlin.Boolean)), net.onedaybeard.transducers.Transducer((net.onedaybeard.transducers.branch.A, net.onedaybeard.transducers.branch.B)), net.onedaybeard.transducers.Transducer((net.onedaybeard.transducers.branch.A, net.onedaybeard.transducers.branch.B)))/xfTrue) or [xfFalse](branch.md#net.onedaybeard.transducers$branch(kotlin.Function1((net.onedaybeard.transducers.branch.B, kotlin.Boolean)), net.onedaybeard.transducers.Transducer((net.onedaybeard.transducers.branch.A, net.onedaybeard.transducers.branch.B)), net.onedaybeard.transducers.Transducer((net.onedaybeard.transducers.branch.A, net.onedaybeard.transducers.branch.B)))/xfFalse), depending on the value returned
by [test](branch.md#net.onedaybeard.transducers$branch(kotlin.Function1((net.onedaybeard.transducers.branch.B, kotlin.Boolean)), net.onedaybeard.transducers.Transducer((net.onedaybeard.transducers.branch.A, net.onedaybeard.transducers.branch.B)), net.onedaybeard.transducers.Transducer((net.onedaybeard.transducers.branch.A, net.onedaybeard.transducers.branch.B)))/test). |
| [cat](cat.md) | `fun <A> cat(): `[`Transducer`](-transducer/index.md)`<A, Iterable<A>>`<br>Creates a transducer that transforms a reducing function by accepting
an iterable of the expected input type and reducing it |
| [collect](collect.md) | `fun <A> collect(collector: () -> MutableCollection<A> = { mutableListOf<A>() }, sort: (A, A) -> Int): `[`Xf`](-xf.md)`<Iterable<A>, A>`<br>Returns a transducer consuming all input, and then releases the
input as an [Iterable](#) collection.`fun <A> collect(collector: () -> MutableCollection<A> = { mutableListOf<A>() }, sort: `[`Comparator`](http://docs.oracle.com/javase/6/docs/api/java/util/Comparator.html)`<A>? = null): `[`Transducer`](-transducer/index.md)`<Iterable<A>, A>`<br>Returns a transducer consuming all input, before releasing the
accumulated input as an [Iterable](#) collection. |
| [completing](completing.md) | `fun <R, T> completing(sf: `[`StepFunction`](-step-function/index.md)`<R, T>): `[`ReducingFunction`](-reducing-function/index.md)`<R, T>`<br>Takes a step function and turns it into a reducing function. If |
| [compose](compose.md) | `fun <A, B, C> compose(left: `[`Transducer`](-transducer/index.md)`<B, C>, right: `[`Transducer`](-transducer/index.md)`<A, B>): `[`Transducer`](-transducer/index.md)`<A, C>`<br>Composes a transducer with another transducer, yielding a new transducer that |
| [copy](copy.md) | `fun <A> copy(): `[`Transducer`](-transducer/index.md)`<A, A>` |
| [count](count.md) | `fun <A> count(): `[`Transducer`](-transducer/index.md)`<Int, A>`<br>Returns a transducer counting the number of input. |
| [debug](debug.md) | `fun <A> debug(tag: String, indent: Int = 0): `[`Transducer`](-transducer/index.md)`<A, A>`<br>Returns a debug-assisting transducer. This transducer
prints each input, and the initial plus final results. |
| [dedupe](dedupe.md) | `fun <A : Any> dedupe(): `[`Transducer`](-transducer/index.md)`<A, A>`<br>Creates a transducer that transforms a reducing function such that
consecutive identical input values are removed, only a single value
is processed. |
| [distinct](distinct.md) | `fun <A> distinct(): `[`Transducer`](-transducer/index.md)`<A, A>` |
| [drop](drop.md) | `fun <A> drop(n: Int): `[`Transducer`](-transducer/index.md)`<A, A>`<br>Creates a transducer that transforms a reducing function such that
it skips n inputs, then processes the rest of the inputs. |
| [dropWhile](drop-while.md) | `fun <A> dropWhile(p: (A) -> Boolean): `[`Transducer`](-transducer/index.md)`<A, A>`<br>Creates a transducer that transforms a reducing function such that
it skips inputs as long as the provided predicate returns true.
Once the predicate returns false, the rest of the inputs are
processed. |
| [filter](filter.md) | `fun <A> filter(p: (A) -> Boolean): `[`Transducer`](-transducer/index.md)`<A, A>`<br>Creates a transducer that transforms a reducing function by applying a
predicate to each input and processing only those inputs for which the
predicate is true. |
| [healthInspector](health-inspector.md) | `fun <A> healthInspector(tag: String? = null, indent: Int = 0): `[`Transducer`](-transducer/index.md)`<A, A>` |
| [intoList](into-list.md) | `fun <R : MutableList<A>, A, B> intoList(xf: `[`Transducer`](-transducer/index.md)`<A, B>, init: R = mutableListOf<A>() as R, input: Iterable<B>): R` |
| [intoSet](into-set.md) | `fun <R : MutableSet<A>, A, B> intoSet(xf: `[`Transducer`](-transducer/index.md)`<A, B>, init: R = mutableSetOf<A>() as R, input: Iterable<B>): R` |
| [keep](keep.md) | `fun <A : Any> keep(f: (A) -> A?): `[`Transducer`](-transducer/index.md)`<A, A>`<br>Creates a transducer that transforms a reducing function by applying a
function to each input and processing the resulting value, ignoring values
that are null. |
| [keepIndexed](keep-indexed.md) | `fun <A : Any> keepIndexed(f: (Int, A) -> A?): `[`Transducer`](-transducer/index.md)`<A, A>`<br>Creates a transducer that transforms a reducing function by applying a
function to each input and processing the resulting value, ignoring values
that are null. |
| [map](map.md) | `fun <A, B> map(f: (B) -> A): `[`Transducer`](-transducer/index.md)`<A, B>`<br>Creates a transducer that transforms a reducing function by applying a mapping
function to each input. |
| [mapPair](map-pair.md) | `fun <B, K : Any, V : Any> mapPair(l: `[`Xf`](-xf.md)`<K, B>, r: `[`Xf`](-xf.md)`<V, B>): `[`Xf`](-xf.md)`<Pair<K, V>, B>`<br>Returns a transducer creating [Pair](#)s, with values provided
via transducers [l](map-pair.md#net.onedaybeard.transducers$mapPair(net.onedaybeard.transducers.Transducer((net.onedaybeard.transducers.mapPair.K, net.onedaybeard.transducers.mapPair.B)), net.onedaybeard.transducers.Transducer((net.onedaybeard.transducers.mapPair.V, net.onedaybeard.transducers.mapPair.B)))/l) and [r](map-pair.md#net.onedaybeard.transducers$mapPair(net.onedaybeard.transducers.Transducer((net.onedaybeard.transducers.mapPair.K, net.onedaybeard.transducers.mapPair.B)), net.onedaybeard.transducers.Transducer((net.onedaybeard.transducers.mapPair.V, net.onedaybeard.transducers.mapPair.B)))/r). Each value transducer runs a full
transducible process/lifecycle per input, allowing for
more sophisticated transducers at the cost of performance. |
| [mapcat](mapcat.md) | `fun <A, B : Iterable<A>, C> mapcat(f: (C) -> B): `[`Transducer`](-transducer/index.md)`<A, C>`<br>Creates a transducer that transforms a reducing function using
a composition of map and cat. |
| [mux](mux.md) | `fun <A, B> mux(vararg xfs: `[`Signal`](-signal/index.md)`<A, B>, promiscuous: Boolean = false): `[`Transducer`](-transducer/index.md)`<A, B>`<br>Returns a multiplexing transducer, routing input through different
transducers. Transducer route is selected based on the outcome of
[Signal.selector](-signal/selector.md), evaluated in sequential order. Unmatched input
are discarded. |
| [pairCat](pair-cat.md) | `fun <F, A> pairCat(): `[`Xf`](-xf.md)`<Pair<F, A>, Pair<F, Iterable<A>>>`<br>Returns a transducer concatenating pairs of `Pair<A, Iterable<B>>` into
`Pair<A, B>`. |
| [partitionAll](partition-all.md) | `fun <A> partitionAll(n: Int): `[`Transducer`](-transducer/index.md)`<Iterable<A>, A>`<br>Creates a transducer that transforms a reducing function that processes
iterables of input into a reducing function that processes individual inputs
by gathering series of inputs into partitions of a given size, only forwarding
them to the next reducing function when enough inputs have been accrued. Processes
any remaining buffered inputs when the reducing process completes. |
| [partitionBy](partition-by.md) | `fun <A, P> partitionBy(f: (A) -> P): `[`Transducer`](-transducer/index.md)`<Iterable<A>, A>`<br>Creates a transducer that transforms a reducing function that processes
iterables of input into a reducing function that processes individual inputs
by gathering series of inputs for which the provided partitioning function returns
the same value, only forwarding them to the next reducing function when the value
the partitioning function returns for a given input is different from the value
returned for the previous input. |
| [plus](plus.md) | `operator fun <A, B, C> `[`Transducer`](-transducer/index.md)`<B, C>.plus(right: `[`Transducer`](-transducer/index.md)`<A, in B>): `[`Transducer`](-transducer/index.md)`<A, C>` |
| [randomSample](random-sample.md) | `fun <A : Any> randomSample(prob: Double): `[`Transducer`](-transducer/index.md)`<A, A>`<br>Creates a transducer that transforms a reducing function such that
it has the specified probability of processing each input. |
| [reduce](reduce.md) | `fun <R, T> reduce(f: `[`ReducingFunction`](-reducing-function/index.md)`<R, T>, result: R, input: Iterable<T>, reduced: `[`AtomicBoolean`](http://docs.oracle.com/javase/6/docs/api/java/util/concurrent/atomic/AtomicBoolean.html)` = AtomicBoolean(), completing: Boolean = true): R`<br>Applies given reducing function to current result and each T in input, using
the result returned from each reduction step as input to the next step. Returns
final result. |
| [reducePair](reduce-pair.md) | `fun <R, F, T> reducePair(f: `[`ReducingFunction`](-reducing-function/index.md)`<R, Pair<F, T>>, result: R, input: Pair<F, Iterable<T>>, reduced: `[`AtomicBoolean`](http://docs.oracle.com/javase/6/docs/api/java/util/concurrent/atomic/AtomicBoolean.html)` = AtomicBoolean()): R`<br>Applies given reducing function to current result and each T in input, using
the result returned from each reduction step as input to the next step. Returns
final result. |
| [remove](remove.md) | `fun <A> remove(p: (A) -> Boolean): `[`Transducer`](-transducer/index.md)`<A, A>`<br>Creates a transducer that transforms a reducing function by applying a
predicate to each input and not processing those inputs for which the
predicate is true. |
| [replace](replace.md) | `fun <A> replace(smap: Map<A, A>): `[`Transducer`](-transducer/index.md)`<A, A>`<br>Creates a transducer that transforms a reducing function such that
inputs that are keys in the provided map are replaced by the corresponding
value in the map. |
| [resultGate](result-gate.md) | `fun <A> resultGate(count: Int): `[`Transducer`](-transducer/index.md)`<A, A>`<br>Returns a transducer ensuring *completion* is calculated once, used
by [branch](branch.md)ing/[mux](mux.md)ing transducers. |
| [sort](sort.md) | `fun <A> sort(sort: (o1: A, o2: A) -> Int): `[`Transducer`](-transducer/index.md)`<A, A>`<br>Returns a transducer collecting all input, before releasing
each element in sorted order. |
| [subduce](subduce.md) | `fun <A : Any, B> subduce(rf: `[`ReducingFunction`](-reducing-function/index.md)`<A, B>, input: B, reduced: `[`AtomicBoolean`](http://docs.oracle.com/javase/6/docs/api/java/util/concurrent/atomic/AtomicBoolean.html)` = AtomicBoolean()): A`<br>Performs a full transduction on a single input. Typically,
used in conjunction with [subduce](subduce.md). Useful for construction
of pairs, tuples and similar data structures - using
separate transducers per field. |
| [subducing](subducing.md) | `fun <A : Any, B> subducing(xf: `[`Xf`](-xf.md)`<A, B>): `[`Rf`](-rf.md)`<A, B>`<br>Returns a specialized [ReducingFunction](-reducing-function/index.md) for [xf](subducing.md#net.onedaybeard.transducers$subducing(net.onedaybeard.transducers.Transducer((net.onedaybeard.transducers.subducing.A, net.onedaybeard.transducers.subducing.B)))/xf), treating each
input as a full transducible process - invoking each of the
three [ReducingFunction.apply](-reducing-function/apply.md) functions once.`fun <A : Any, B> subducing(xf: `[`Xf`](-xf.md)`<A, B>, init: () -> A): `[`Rf`](-rf.md)`<A, B>`<br>Returns a specialized [ReducingFunction](-reducing-function/index.md), treating each
input as a full transducible process - invoking each of the
three [ReducingFunction.apply](-reducing-function/apply.md) functions once. |
| [sum](sum.md) | `fun <A : Number> sum(): `[`Transducer`](-transducer/index.md)`<A, A>`<br>Calculates sum of all input.`fun <A : Number, B> sum(f: (b: B) -> A): `[`Transducer`](-transducer/index.md)`<A, B>`<br>Calculates sum based on values produced by [f](sum.md#net.onedaybeard.transducers$sum(kotlin.Function1((net.onedaybeard.transducers.sum.B, net.onedaybeard.transducers.sum.A)))/f). |
| [take](take.md) | `fun <A> take(n: Int): `[`Transducer`](-transducer/index.md)`<A, A>`<br>Creates a transducer that transforms a reducing function such that
it only processes n inputs, then the reducing process stops. |
| [takeNth](take-nth.md) | `fun <A> takeNth(n: Int): `[`Transducer`](-transducer/index.md)`<A, A>`<br>Creates a transducer that transforms a reducing function such that
it processes every nth input. |
| [takeWhile](take-while.md) | `fun <A> takeWhile(p: (A) -> Boolean): `[`Transducer`](-transducer/index.md)`<A, A>`<br>Creates a transducer that transforms a reducing function such that
it processes inputs as long as the provided predicate returns true.
If the predicate returns false, the reducing process stops. |
| [transduce](transduce.md) | `fun <R, A, B> transduce(xf: `[`Transducer`](-transducer/index.md)`<A, B>, rf: `[`ReducingFunction`](-reducing-function/index.md)`<R, A>, input: Iterable<B>): R`<br>Reduces input using transformed reducing function. Transforms reducing function by applying
transducer. Reducing function must implement zero-arity apply that returns initial result
to start reducing process.`fun <R, A, B> transduce(xf: `[`Transducer`](-transducer/index.md)`<A, B>, rf: `[`StepFunction`](-step-function/index.md)`<R, A>, init: R, input: Iterable<B>): R`<br>Reduces input using transformed reducing function. Transforms reducing function by applying
transducer. Step function is converted to reducing function if necessary. Accepts initial value
for reducing process as argument.`fun <R, A, B> transduce(xf: `[`Transducer`](-transducer/index.md)`<A, B>, rf: `[`StepFunction`](-step-function/index.md)`<R, A>, init: R, input: Sequence<B>): R`<br>`fun <R, A, B> transduce(xf: `[`Transducer`](-transducer/index.md)`<A, B>, rf: (R, A) -> R, init: R, input: Iterable<B>): R`<br>`fun <R, A, B> transduce(xf: `[`Transducer`](-transducer/index.md)`<A, B>, rf: (R, A) -> R, init: R, input: Sequence<B>): R` |
