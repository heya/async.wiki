Because [async.FastDeferred](./async.FastDeferred) is modelled after [async.Deferred](./async.Deferred) to be as close to it as possible, `async.FastDeferred-ext` replicates `async.Deferred-ext` with `FastDeferred`-specific algorithms.

This module returns [async.FastDeferred](./async.FastDeferred) adding algorithms from [async.generic.compositions](./async.generic.compositions) as constructor properties instrumented to use `FastDeferred`:

* `FastDeferred.all()`
* `FastDeferred.par()`
* `FastDeferred.any()`
* `FastDeferred.one()`
* `FastDeferred.race()`

Additionally `all()` and `race()` are copied to `FastDeferred.Wrapper`:

* `FastDeferred.Wrapper.all()`
* `FastDeferred.Wrapper.race()`
