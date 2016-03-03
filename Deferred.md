## Constructor

```js
var deferred = new Deferred(function (reason) { ... });
```

Constructs a new, unresolved, Deferred object. The optional argument can be used to pass in the *canceller* function which
will only be called in the event the Deferred is cancelled and will have a chance of prematurely terminating the asynchronous process that was supposed to resolve it in the first place.

## `resolve()`

```js
deferred.resolve(valueOrPromise, catchUnhandled);
```

Resolves the deferred to a non-promise value or another promise. Optional argument `catchUnhandled` is used the same way as in `Promise.cancel`.

## `reject()`

```js
deferred.reject(valueOrPromise, catchUnhandled);
```

Rejects the deferred with a non-promise value or with another promise. Optional argument `catchUnhandled` is used the same way as in `Promise.cancel`.

## `progress()`

```js
deferred.progress(value);
```

Executes progress callbacks throughout the dependency chain, passing `value` -- which must not be a promise -- to every one of them.
