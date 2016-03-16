Module `index` serves as the main entry point to the package. It exposes algorithms of [async.generic.compositions](./async.generic.compositions) instrumented to use `Promise`. It returns an object with following properties:

* `all()`
* `par()`
* `any()`
* `one()`
* `race()`

If `Promise` is not defined, then it returns `null`.