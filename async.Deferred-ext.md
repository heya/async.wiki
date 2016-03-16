Module `Deferred-ext` returns [async.Deferred](./async.Deferred) adding algorithms from [async.generic.compositions](./async.generic.compositions) as constructor properties instrumented to use `Deferred`:

* `Deferred.all()`
* `Deferred.par()`
* `Deferred.any()`
* `Deferred.one()`
* `Deferred.race()`

Additionally `all()` and `race()` are copied to `Deferred.Wrapper`:

* `Deferred.Wrapper.all()`
* `Deferred.Wrapper.race()`

