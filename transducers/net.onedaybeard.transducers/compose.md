[transducers](../index.md) / [net.onedaybeard.transducers](index.md) / [compose](.)

# compose

`fun <A, B, C> compose(left: `[`Transducer`](-transducer/index.md)`<B, C>, right: `[`Transducer`](-transducer/index.md)`<A, B>): `[`Transducer`](-transducer/index.md)`<A, C>` [(source)](https://github.com/junkdog/transducers-kotlin/blob/master/src/main/kotlin/net/onedaybeard/transducers/Transducers.kt)

Composes a transducer with another transducer, yielding a new transducer that

### Parameters

`left` - left hand transducer

`right` - right hand transducer