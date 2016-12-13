Transitions using a [generator](https://github.com/Profiscience/ko-component-router/blob/next/docs/middleware.md#generator-middleware)
```javascript
ko.router.use(function * (ctx) {
  yield
  yield new Promise((resolve) => $(ctx.element).fadeIn(resolve))
  yield new Promise((resolve) => $(ctx.element).fadeOut(resolve))
})
```

or in environments without generator support, use a [lifecycle object](https://github.com/Profiscience/ko-component-router/blob/next/docs/middleware.md#lifecycle-object)
```javascript
ko.router.use((ctx) => ({
  afterRender(done) { $(ctx.element).fadeIn(done) },
  beforeDispose(done) { $(ctx.element).fadeOut(done) }
}))
```