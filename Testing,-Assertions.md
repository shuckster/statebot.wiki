# `statebot` 🤖 docs

```js
import { Statebot } from 'statebot'
import { routeIsPossible, assertRoute } from 'statebot/assert'

var machine = Statebot('name', { ... })

assertRoute(machine, 'pending -> resolved -> done', { ... })
```

...TBD...