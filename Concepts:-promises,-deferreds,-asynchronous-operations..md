The implementation of promises in Heya follows in footsteps of Dojo (and, therefore, Twisted) by providing
a compatible base API subset. It refines the concepts inherited from Dojo by painstakingly specifying the
API behavior in all corner cases and furnishes a compact and efficient implementation compliant to this spec.
An extended API fully compatible with Dojo 1.x could be built with an additional facade layer; it is not
required by other Heya facilities and was therefore omitted from the initial version.

## Concepts

### Existing standards

Years of unregulated implementation of promises have culminated with ES6's [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise). Not all concepts were included, but it provides a baseline API. It is suggested to start by reading the official docs:

* [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) &mdash; read to understand concepts, and get an overview of what functionality is available.
* Instance methods:
  * [`then()`](https: //developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/then) &mdash; the most important method, which encapsulates the essence of promises.
  * [`catch()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/catch) &mdash; the asynchronous error handling.
* Modest means to organize multiple parallel asynchronous operations:
  * [`all()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/all) &mdash; run operations waiting when they all finish.
  * [`race()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/race) &mdash; run operations waiting for the first one to finish.
* Produce finalized promises:
  * [`resolve()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/resolve) &mdash; make a resolved promise.
  * [`reject()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/reject) &mdash; make a rejected promise.

But to better understand the underlying ideas, and what was left out on the cutting table of standard promises, please continue to read this document.

### Promise

An object encapsulating the result of a potentially asynchronous computation or process that can be extracted
with help of its `then()` or `done()` methods.

#### Resolution and rejection

The result of a promise may obtain in one of two forms: *resolution*, which is a conceptual equivalent of returned
value or *rejection*, which is an equivalent of an exception. Unhandled rejections may be converted to actual
Javascript exceptions.

#### Resolved vs. unresolved promises

An unresolved promise does not yet have its result available but is guaranteed &mdash; subject to completion of the
associated asynchronous process &mdash; to provide one at a later time. A resolved promise does have its result available
immediately. The user of a promise should generally be prepared that callbacks passed to `then()` and/or `done()`
may be executed either synchronously (i.e. before the API method returns) or asynchronously (i.e. after user's code
returns control to the interpreter). A rejected promise also has its result &mdash; in the form of a rejection &mdash; available immediately.

#### Chaining promises

Method `then()` is used to extract the result from a promise and issue another, *dependent* promise which will be
resolved after the appropriate callback passed into `then()` executes and returns a non-promise value or a resolved
promise, **or** after the un-resolved promise returned by the callback is resolved. It is possible to transform promise
rejection into resolution and vice versa using chaining.

Method `done()` is used to end the chain without creating a dependent promise object and is equivalent to `then()`
other than for this performance optimization.

##### Callbacks and errbacks

Both `then()` and `done()` accept two separate callback functions intended to handle resolution and rejection
respectively. By convention, the first one is called *callback* and the second one *errback*.

#### Native promise

The implementation of promise provided by Heya; provides additional functionality related to promise
*cancellation* and propagation of progress events. Native promises should not be constructed directly; the native promise constructor is available as `Deferred.Promise` only for the purposes of `instanceof` checks.

If a Heya API construct a promise internally, it can be "instrumented" to work with native Heya promises, or a standard one.
Any Heya API said to return a promise is guaranteed to return an "instrumented" promise object. 

##### Promise cancellation

An unresolved promise may be *cancelled*, leading to its rejection; if the promise was obtained by chaining from another
promise, the parent promise will also be cancelled in case it has no other dependendents.

THe cancellation is a subject of an underlying promise supporting this functionality.

#### Foreign promise

An implementation of promise compatible with the same concept, but provided by a 3rd party or standard library. Heya APIs
accepting promise arguments are generally expected to interoperate with foreign promises; exceptions are flagged
explicitly in the documentation. It is sufficient for a foreign promise to implement `then()`.

### Deferred

Also known as a *future*; an object used to associate the asynchronous process with a promise. In Heya implementation,
`Deferred` is a subclass of a promise that supplies additional API methods to initiate resolution or rejection
of a promise chain as well as a provision to cancel the underlying process in case when the associated promise is
cancelled.

It is simple to approximate a deferred object with a standard `Promise`:

```js
function makeDeferred () {
  var resolve, reject,
      promise = new Promise(function executor (res, rej) {
        resolve = res;
        reject  = rej;
      });
  return {
    resolve: resolve,
    reject:  reject,
    promise: promise
  };
}
```

Alternatively a promise can be approximated by a deferred:

```js
function makePromise (executor) {
  var deferred = new Deferred();
  executor(deferred.resolve.bind(deferred), deferred.reject.bind(deferred));
  return deferred; // assuming this is how we produce a promise
  // return deferred.promise; // FastDeferred uses this way to produce a promise.
}
```
