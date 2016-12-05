Technically, you don't *have* to pass a component name, instead opting to set the component dynamically.

e.g.

```javascript
{
  '/': (ctx) => {
    if (somethingIsTrue)
      ctx.router.component('component-a')
    else
      ctx.router.component('component-b')
  }
}
```