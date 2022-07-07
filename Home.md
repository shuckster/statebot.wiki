# `statebot` 🤖 docs

```js
import { Statebot, isStatebot } from 'statebot'
import { routeIsPossible, assertRoute } from 'statebot/assert'
import { useStatebot, useStatebotEvent, useStatebotFactory } from 'statebot/hooks/[react|mithril]'
```

Describe the states of a program using a flowchart-like syntax. Statebot is an [FSM](https://en.wikipedia.org/wiki/Finite-state_machine).

You're reading the documentation. Other exits are:

- The [README file](https://github.com/shuckster/statebot/blob/master/README.md)
- The [Github Repo](https://github.com/shuckster/statebot)
- `useStatebot` with [React](https://github.com/shuckster/statebot/tree/master/hooks/react) and [Mithril](https://github.com/shuckster/statebot/tree/master/hooks/mithril) Hooks
- The shell-script version, [Statebot-sh](https://github.com/shuckster/statebot-sh)

### Jump right in

Play around with an example that uses React in [this CodeSandbox](https://codesandbox.io/s/statebot-react-ot3xe?file=/src/Loader.js).

You can install Statebot into your `npm` project:

```sh
npm i statebot
```

```js
import statebot from 'statebot'
```

Or non-`npm` project:

```html
<script src="https://unpkg.com/statebot@2.9.3/dist/browser/statebot.min.js"></script>
```

```js
const { Statebot } = statebot
// Make machines with Statebot()

const { isStatebot, routeIsPossible, assertRoute } = statebot
// These are assertion helpers you can use for testing
```

### Example machine that behaves like a Promise

```js
var machine = Statebot('promise-like', {
  chart: `
    // Describe each state and its allowed transitions
    idle -> pending ->
      resolved | rejected

    // ...and we're done
    resolved -> done
    rejected -> done
  `,
  startIn: 'idle',
})

machine.canTransitionTo('pending')
// true

machine.enter('pending')
machine.statesAvailableFromHere()
// ["resolved", "rejected"]
```

Hook-up events with `performTransitions()`:

```js
machine.performTransitions({
  'pending -> resolved': {
    on: 'data-loaded',
  },
  'pending -> rejected': {
    on: ['timeout', 'data-error'],
    then: (msg) => {
      console.warn('Uh oh...', msg)
    },
  },
  'resolved | rejected -> done': {
    on: 'thats-all-folks',
  },
})

machine.emit('data-error', 'Did you hear that?')
```

Here's the [API](https://github.com/shuckster/statebot/wiki/API):

| Hitchers                           | Status                                                    | Actions              |
| ---------------------------------- | --------------------------------------------------------- | -------------------- |
| .performTransitions() / .onEvent() | .canTransitionTo() / .statesAvailableFromHere() / .peek() | .emit() / .Emit()    |
| .onTransitions()                   | .currentState() / .previousState() / .history()           | .enter() / .Enter()  |
| .onEntering() / .onEntered()       | .inState() / .InState()                                   | .pause() / .resume() |
| .onExiting() / .onExited()         | .info() / .inspect() / .name()                            | .reset()             |
| .onSwitching() / .onSwitched()     | .paused()                                                 |                      |
