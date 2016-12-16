Technically, you don't *have* to pass a component name, instead opting to set the component dynamically...

```javascript
{
  '/': (ctx) => {
    if (somethingIsTrue)
      ctx.route.component = 'component-a'
    else
      ctx.route.component = 'component-b'
  }
}
```