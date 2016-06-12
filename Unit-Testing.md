Alongside the `dist` build, ko-component-router comes with a modular babel-ified `lib` directory that lends itself to easy unit testing. Refer to the following example for unit testing components that make use of the router.

```javascript
import ko from 'knockout'
import RouterContext from 'ko-component-router/lib/context'
// const RouterContext = require('ko-component-router/lib/context').default in a commonjs environment
import 'ko-component-router/lib/binding'
import { renderComponent } from 'ko-component-tester'
import parentRouterRoutes from '../path/to/routes'
import routes from './path/to/routes'

// this assumes you are using webpack or a similar tool
// to write your templates in HTML. Adjust accordingly.
import template from './path/to/template.html'

const parentRouter = new RouterContext({}, { routes: parentRouterRoutes, base: '/root' })
const $router = new RouterContext({ $parentContext: { $router: parentRouter } }, { routes: childRouterRoutes })

describe('<app-nav/>', () => {
  const $el = renderComponent({ template }, { params }, { $router })

  it('has home link', () => expect($el.find('a[href=/root/instructor]')).to.exist)
})

```

Related:
- [ko-component-tester#renderComponent](https://github.com/Profiscience/ko-component-tester#rendercomponentcomponent-params-bindingcontext)