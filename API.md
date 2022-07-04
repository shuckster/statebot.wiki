# `statebot` 🤖 docs

```js
import { Statebot, isStatebot, routeIsPossible, assertRoute } from 'statebot'

var machine = Statebot('name', { ... })
```

## Hitchers

### #️⃣ `performTransitions()`

```js
machine.performTransitions(transitions)
```

- Perform transitions when events happen.

| Parameter   | Type              | Description                                                                                                                                                                                                                                    |
| ----------- | ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| transitions | object / function | Configuration in the form of an object, or a function that returns an object. If a function is used, there will be a single argument passed-in: an object with the following methods attached as a convenience: `{ enter, emit, Enter, Emit }` |

| Returns  | Description                                                 |
| -------- | ----------------------------------------------------------- |
| function | A function that removes all listeners added by this method. |

Use `then` to optionally add callbacks to those transitions. If a `then` method returns a function, it will be invoked when the state is _exited_ in the same manner as if an `.onExiting()` handler was created using it.

<details>
<summary><code>Example</code></summary>

```js
var machine = Statebot('complex-form', {
  chart: `
    idle ->
      update

    // Maybe things take a long time...
    update ->
      waiting -> waiting-a-while

    // Which path will we take?
    waiting | waiting-a-while ->
      success | failed | timeout

    // All done!
    success | failed | timeout ->
      done
  `,
})

machine.performTransitions(({ Enter, emit }) => ({
  'idle -> update': {
    on: 'user-saved',
    then: (data) => {
      console.log('Sending data: ', data)

      sendData(data).then(Enter('success')).catch(Enter('failed'))

      emit('data-sent')
    },
  },
  'update -> waiting': {
    on: 'data-sent',
    then: () => {
      setTimeout(Enter('waiting-a-while'), 750)
      setTimeout(Enter('timeout'), 5000)
    },
  },
}))

// Just to illustrate that you can mix n' match with onTransitions:
machine.onTransitions({
  'waiting | waiting-a-while -> success': () => {
    console.log('Lovely!')
  },
  'waiting | waiting-a-while -> timeout': () => {
    console.log('Well, at least you have your shoes')
  },
})

machine.emit('user-saved', ['some', 'data'])
// Sending data: ["some", "data"]

function sendData() {
  return new Promise((resolve, reject) => {
    setTimeout(resolve, 1000)
    setTimeout(reject, 750 + Math.round(Math.random() * 750))
  })
}
```

</details>

---

### #️⃣ `onTransitions()`

```js
machine.onTransitions(transitions)
```

- Run callbacks when transitions happen.

| Parameter   | Type              | Description                                                                                                                                                                                                                                    |
| ----------- | ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| transitions | object / function | Configuration in the form of an object, or a function that returns an object. If a function is used, there will be a single argument passed-in: an object with the following methods attached as a convenience: `{ enter, emit, Enter, Emit }` |

| Returns  | Description                                                 |
| -------- | ----------------------------------------------------------- |
| function | A function that removes all listeners added by this method. |

If a callback returns a function, it will be invoked when the state is _exited_ in the same manner as if an `.onExiting()` handler was created using it.

<details>
<summary><code>Example</code></summary>

```js
var machine = Statebot('half-duplex', {
  chart: `
    idle -> sending | receiving -> done
  `,
})

machine.onTransitions({
  'idle -> sending': () => {
    sendData()
      .then(machine.Enter('done', 'sent'))
      .catch(machine.Enter('done', 'failed'))
  },
  'idle -> receiving': () => {
    receiveData()
      .then(machine.Enter('done', 'received'))
      .catch(machine.Enter('done', 'failed'))
  },
  'sending | receiving -> done': (whatHappened) => {
    console.log('All finished: ', whatHappened)
  },
})

machine.enter('sending')

function sendData() {
  return new Promise((resolve, reject) => {
    setTimeout(resolve, 1000)
    setTimeout(reject, 750 + Math.round(Math.random() * 750))
  })
}

function receiveData() {
  return new Promise((resolve, reject) => {
    setTimeout(resolve, 1000)
    setTimeout(reject, 750 + Math.round(Math.random() * 750))
  })
}
```

```js
// The above example using a function for config
// prettier-ignore
machine.onTransitions(({ Enter }) => ({
  'idle -> sending': () =>
    sendData()
      .then(Enter('done', 'sent'))
      .catch(Enter('done', 'failed')),

  'idle -> receiving': () =>
    receiveData()
      .then(Enter('done', 'received'))
      .catch(Enter('done', 'failed')),

  'sending | receiving -> done': (whatHappened) => {
    console.log('All finished: ', whatHappened)
  },
}))

// etc...
```

</details>

---

### #️⃣ `onEvent()`

```js
machine.onEvent(name, cb)
```

- Adds a listener that runs a callback immediately after the specified event is called.

| Parameter | Type     | Description     |
| --------- | -------- | --------------- |
| name      | string   | The event name. |
| cb        | function | The callback.   |

| Returns  | Description                           |
| -------- | ------------------------------------- |
| function | A function that removes the listener. |

<details>
<summary><code>Example</code></summary>

```js
var machine = Statebot('traffic-lights', {
  chart: `
    go ->
      prepare-to-stop ->
      stop

    // ...gotta keep that traffic flowing
    stop ->
      prepare-to-go ->
      go
  `,
})

machine.performTransitions({
  'stop -> prepare-to-go -> go': { on: 'timer' },
  'go -> prepare-to-stop -> stop': { on: 'timer' },
})

machine.onEvent('timer', () => {
  redrawTrafficLights()
})

setInterval(machine.Emit('timer'), 2000)
```

</details>

---

### #️⃣ `on*()`

```js
machine.on * (name, cb)
```

- A range of convenience methods for adding listeners.

| Transition    | Adds a listener that runs a callback immediately...          |
| ------------- | ------------------------------------------------------------ |
| `onEntering`  | ... BEFORE the specified-state becomes the current one.      |
| `onEntered`   | ... AFTER the specified-state becomes the current one.       |
| `onExiting`   | ... BEFORE the specified-state is no longer the current one. |
| `onExited`    | ... AFTER the specified-state is no longer the current one.  |
| `onSwitching` | ... before ANY state-change.                                 |
| `onSwitched`  | ... after ANY state-change.                                  |

| Returns  | Description                           |
| -------- | ------------------------------------- |
| function | A function that removes the listener. |

<details>
<summary><code>Example</code></summary>

```js
var machine = Statebot('half-duplex', {
  chart: `
    idle -> sending | receiving -> done
  `,
})

machine.onEntering('done', (fromState) => {
  console.log('Entering from:', fromState)
})

machine.onEntered('done', () => {
  console.log('We made it!')
})

machine.onExiting('idle', (toState) => {
  console.log('Heading to:', toState)
})

machine.onExited('idle', () => {
  console.log('Peace out!')
})

machine.onSwitching((toState, fromState) => {
  console.log(`Going from "${fromState}" to "${toState}"`)
})

machine.onSwitched((toState, fromState) => {
  console.log(`We went from "${fromState}" to "${toState}"`)
})

machine.enter('sending')
machine.enter('done')
```

</details>

---

## Status

### #️⃣ `canTransitionTo()`

```js
machine.canTransitionTo(states, options?)
```

Tests to see if we can transition to the specified state from the .currentState().

| Parameter             | Type                   | Description                                                                                                                                                                                                        |
| --------------------- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| state                 | string / Array<string> |                                                                                                                                                                                                                    |
| options               | object?                |                                                                                                                                                                                                                    |
| options.afterEmitting | string                 | Can test if a certain state will be entered after emitting an event. Use `{ afterEmitting: 'eventName' }` as the second argument. Works only after using `.performTransitions()` to wire-up events to transitions. |

| Returns |
| ------- |
| boolean |

If more than one state is specified, true is returned only if ALL states are available.

See also: `.peek()`.

<details>
<summary><code>Example</code></summary>

```js
var machine = Statebot('game-menus', {
  chart: `
    loading ->
      menu ->
           play |
        options |
          sound |
           quit

    // Go back to menu
    play | options | sound -> menu

    // Can quit from main game, too
    play -> quit
  `,
})

machine.canTransitionTo('play')
// false

machine.enter('menu')
machine.canTransitionTo(['play', 'options'])
// true

machine.canTransitionTo('play', {
  afterEmitting: 'startGame',
})
// false
```

</details>

---

### #️⃣ `statesAvailableFromHere()`

```js
machine.statesAvailableFromHere(state?)
```

Return an array of states accessible from the state specified. If no state is passed-in, the `.currentState()` is used.

| Parameter | Type    | Description                                         |
| --------- | ------- | --------------------------------------------------- |
| state     | string? | The state to check. .currentState() if unspecified. |

| Returns       |
| ------------- |
| Array<string> |

<details>
<summary><code>Example</code></summary>

```js
var machine = Statebot('half-duplex', {
  chart: `
    idle -> sending | receiving -> done
  `,
})

machine.statesAvailableFromHere()
// ["sending", "receiving"]

machine.statesAvailableFromHere('receiving')
// ["done"]
```

</details>

---

### #️⃣ `peek()`

```js
machine.peek(eventName, stateObject?)
```

Return the state the machine will be in after `.emit()`'ing the specified event.

| Parameter   | Type    | Description                                                                                                                                                                                                                                                                                                           |
| ----------- | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| eventName   | string  |                                                                                                                                                                                                                                                                                                                       |
| stateObject | object? | If stateObject is `undefined`, `.peek()` defaults to returning `.currentState()` if the event will NOT trigger a transition. Otherwise, `stateObject` will be used as a key/value lookup, with key being the predicted state, and value being the corresponding literal or function to be run and its value returned. |

| Returns             |
| ------------------- |
| string / null / any |

Works only after using `.performTransitions()`.

See also: `.canTransitionTo(state, .afterEmitting )`.

<details>
<summary><code>Example</code></summary>

```js
var machine = Statebot('peek-a-boo', {
  chart: `
    idle -> running
  `,
})

machine.performTransitions({
  'idle -> running': {
    on: 'start',
  },
})

machine.peek('start')
// "running"

machine.peek('start', {
  running: () => 'will be in the running state',
})
// "will be in the running state"

machine.peek('unknown')
// "idle"
// Logs: Statebot[peek-a-boo]: Event not handled: "unknown"

machine.peek('unknown', {
  running: () => 'will be in the running state',
})
// null
// Logs: Statebot[peek-a-boo]: Event not handled: "unknown"

machine.emit('start')
machine.peek('start')
// "running"
// Logs: Statebot[peek-a-boo]: Will not transition after emitting: "start"
```

</details>

---

### #️⃣ `currentState()`

```js
machine.currentState()
```

| Returns |
| ------- |
| string  |

Returns the current state.

<details>
<summary><code>Example</code></summary>

```js
var machine = Statebot('coroutine', {
  chart: `
    suspended -> running -> (suspended | dead)
  `,
})

machine.currentState()
// "suspended"
```

</details>

---

### #️⃣ `previousState()`

```js
machine.previousState()
```

Returns the previous state.

| Returns            |                                                                                                                                |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| string / undefined | The previous state, or `undefined` if there isn't one (ie; you have just called `.reset()` , or the machine has just started.) |

<details>
<summary><code>Example</code></summary>

```js
var machine = Statebot('simple-sender', {
  chart: `
    idle -> sending -> done
  `,
})

machine.enter('sending')
machine.previousState()
// "idle"
```

</details>

---

### #️⃣ `history()`

```js
machine.history()
```

Returns all states the machine has been in so far, up to a limit set by `historyLimit` in `statebotOptions`.

| Returns       | Description                  |
| ------------- | ---------------------------- |
| Array<string> | A copy of the state-history. |

<details>
<summary><code>Example</code></summary>

```js
var machine = Statebot('downloader', {
  chart: `
    loading -> (failure | success)
      failure -> loading
      success -> done
  `,
  historyLimit: 4,
})

machine.enter('failure')
machine.enter('loading')
machine.enter('success')
machine.enter('done')
machine.history()
// ["failure", "loading", "success", "done"]
```

</details>

---

### #️⃣ `inState()` / `InState()`

```js
machine.inState(state, outputWhenTrue?, fnArgs?)
```

Checks if the `.currentState()` matches the specified state, immediately returning either true or false.

If `outputWhenTrue` is specified, then it will be returned instead of true, and null will be returned instead of false.

If a function is specified, then its return-value will be used as the true-value.

An object can be used instead of a string, with the keys being the states and the values corresponding to their `outputWhenTrue` value. See the example below.

| Parameter      | Type            | Description                                                                                                                                                                                                   |
| -------------- | --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| state          | string / object | The state to test against. This can be a string if you have a single condition, or an object for multiple. (See example.)                                                                                     |
| outputWhenTrue | any / function? | When a string is specified as the first argment, this becomes an optional true -value that is returned if the state matches. If a function is specified, it will be called and its return value will be used. |
| fnArgs?        | ...any?         | Arguments that will pass into `outputWhenTrue()` if it has been defined as a function.                                                                                                                        |

| Returns              |
| -------------------- |
| boolean / null / any |

<details>
<summary><code>Example</code></summary>

```js
var machine = Statebot('little-revver', {
  chart: `
    idle ->
      (gear-1 | gear-2 | reverse) ->
    idle
  `,
})

machine.inState('idle')
// true

machine.inState('idle', 'Purrrr...')
// "Purrrr..."

machine.enter('gear-1')

// Since v2.7.0:
machine.inState({
  'idle': 'Purrrr...',
  'gear-1': () => 'Chugga-chugga-chugga...',
  'gear-2': () => 'Brumma-brumma-brum-brum...',
  'reverse': false,
})
// "Chugga-chugga-chugga..."

machine.inState('idle', () => {
  console.log('Idling!')
  return 'Purrrr...'
})
// null
// ^ the function is not called at all in the `false` case,
//   so no console.log either.
```

</details>

```js
machine.InState(state, outputWhenTrue?, curriedFnArgs?)
```

Returns a function which, when run, tests that `.currentState()` matches the specified state, returning either true or false.

If `outputWhenTrue` is specified, then it will be returned instead of true, and null will be returned instead of false.

(This is essentially a convenience wrapper around `.inState()`.)

| PARAMETER      | TYPE            | DESCRIPTION                                                                                           |
| -------------- | --------------- | ----------------------------------------------------------------------------------------------------- |
| state          | string          | The state to test against.                                                                            |
| outputWhenTrue | any / function? | Optional true-value. If a function is specified, it will be called and its return value will be used. |
| curriedFnArgs  | ...any?         | Arguments that will curry into `outputWhenTrue()` if it has been defined as a function.               |

| Returns  | Description                        |
| -------- | ---------------------------------- |
| function | A function that calls `.inState()` |

<details>
<summary><code>Example</code></summary>

```js
var machine = Statebot('little-revver', {
  chart: `
    idle ->
      (gear-1 | gear-2 | reverse) ->
    idle
  `,
})

var idling = machine.InState('idle')
var purring = machine.InState('idle', () => {
  console.log('Idling!')
  return 'Purrrr...'
})

idling()
// true

purring()
// Idling!
// "Purrrr..."

machine.enter('gear-1')
purring()
// null
// ^ the function is not called at all in the `false` case,
//   so no console.log either.
```

</details>

---

### #️⃣ `info()`

```js
machine.info()
```

Print information about the current machine to the console.

<details>
<summary><code>Example</code></summary>

```js
var machine = Statebot('half-duplex', {
  chart: `
    idle -> sending | receiving -> done
  `,
})

machine.info()
// [half-duplex]: Information about this state-machine.
// [half-duplex]: Listening for the following state-changes:
// ┌─────────┬─────────────┬────────┐
// │ (index) │   states    │   #    │
// ├─────────┼─────────────┼────────┤
// │    0    │   'done'    │ 'None' │
// │    1    │   'idle'    │ 'None' │
// │    2    │ 'receiving' │ 'None' │
// │    3    │  'sending'  │ 'None' │
// └─────────┴─────────────┴────────┘
// [half-duplex] Listening for the following transitions:
// ┌─────────┬───────────────────┬────────┐
// │ (index) │    transitions    │   #    │
// ├─────────┼───────────────────┼────────┤
// │    0    │ 'idle->receiving' │ 'None' │
// │    1    │  'idle->sending'  │ 'None' │
// │    2    │ 'receiving->done' │ 'None' │
// │    3    │  'sending->done'  │ 'None' │
// └─────────┴───────────────────┴────────┘
// [half-duplex]: Listening for the following events:
// (No information)
```

</details>

---

### #️⃣ `inspect()`

```js
machine.inspect()
```

Get information about the current machine.

Same details as `.info()` in object-form.

| Returns |
| ------- |
| object  |

<details>
<summary><code>Example</code></summary>

```js
var machine = Statebot('half-duplex', {
  chart: `
    idle -> sending | receiving -> done
  `,
})

machine.inspect()
// Will return an object with the following signature:
//  { states, transitions, events }

// These will each have key-values, the key being the name
// and the value being the number of listeners attached.
```

</details>

---

### #️⃣ `name()`

```js
machine.name()
```

Returns the name of the state-machine.

Used for logging and also by assertRoute() for the same.

| Returns | Description                    |
| ------- | ------------------------------ |
| string  | The name of the state-machine. |

<details>
<summary><code>Example</code></summary>

```js
var machine = Statebot('Ay, there’s the rub.', {
  chart: `
    the-question -> (to-be | not-to-be)
      not-to-be -> perchance-to-dream
  `,
})

machine.name()
// "Ay, there’s the rub."
```

</details>

---

### #️⃣ `paused()`

```js
machine.paused()
```

Returns true if the machine is `.pause()`'d

| Returns |
| ------- |
| boolean |

---

## Actions

### #️⃣ `emit()` / `Emit()`

```js
machine.emit(eventName, args?)
```

Immediately emits an event, firing any listeners added using `.performTransitions()` or `.onEvent()`.

| Parameter | Type    | Description                              |
| --------- | ------- | ---------------------------------------- |
| eventName | string  | The event name.                          |
| args      | ...any? | Optional arguments to pass to listeners. |

| Returns | Description                             |
| ------- | --------------------------------------- |
| boolean | Whether or not the event had listeners. |

<details>
<summary><code>Example</code></summary>

```js
var machine = Statebot('basic-form', {
  chart: `
    idle -> sending -> redirect
  `,
})

machine.performTransitions({
  'idle -> sending': {
    on: 'post-data',
    then: (...args) => {
      console.log('Event args: ', args)
      // setTimeout(machine.Enter('redirect'), 5000)
    },
  },
})

machine.emit('post-data', 'Hello, world!')
// Event args: ["Hello, world!"]

machine.currentState()
// "sending"
```

</details>

```js
machine.Emit(eventName, curriedArgs?)
```

Creates a function that emits the specified event.

(This is essentially a convenience wrapper around `.emit()`.)

| Parameter   | Type    | Description                                                                          |
| ----------- | ------- | ------------------------------------------------------------------------------------ |
| eventName   | string  | The desired event to `.emit()`.                                                      |
| curriedArgs | ...any? | Arguments that will curry into the returned `emit()` function whenever it is called. |

| Returns  | Description                                |
| -------- | ------------------------------------------ |
| function | A function that emits the specified event. |

<details>
<summary><code>Example</code></summary>

```js
var machine = Statebot('traffic-lights', {
  chart: `
    go ->
      prepare-to-stop ->
      stop

    // ...gotta keep that traffic flowing
    stop ->
      prepare-to-go ->
      go
  `,
  startIn: 'stop',
})

machine.performTransitions({
  'stop -> prepare-to-go': { on: 'timer' },
  'prepare-to-go -> go': { on: 'timer' },
  'go -> prepare-to-stop': { on: 'timer' },
  'prepare-to-stop -> stop': { on: 'timer' },
})

var nextTrafficLight = machine.Emit('timer')
machine.currentState()
// "stop"

nextTrafficLight()
nextTrafficLight()
nextTrafficLight()

machine.currentState()
// "prepare-to-stop"
```

</details>

---

### #️⃣ `enter()` / `Enter()`

```js
machine.enter(state, args?)
```

Immediately changes to the specified state, so long as it is accessible from the `.currentState()`.

| Parameter | Type    | Description                                         |
| --------- | ------- | --------------------------------------------------- |
| state     | string  | The desired state to switch-to.                     |
| args      | ...any? | Optional arguments to pass to transition callbacks. |

| Returns | Description                       |
| ------- | --------------------------------- |
| boolean | Whether or not the state changed. |

<details>
<summary><code>Example</code></summary>

```js
var machine = Statebot('dialog', {
  chart: `
    idle -> showing-modal -> (saving | idle)
      saving -> idle
  `,
})

machine.currentState()
// "idle"

machine.enter('saving')
// false

// Statebot[dialog]: Invalid transition "idle->saving", not switching
// > Previous transition: "[undefined]->idle"
// > From "idle", valid states are: ["showing-modal"]

machine.enter('showing-modal')
// true
```

</details>

```js
machine.Enter(state, curriedArgs?)
```

Creates a function that changes to the specified state, so long as it is accessible from the `.currentState()`.

(This is essentially a convenience wrapper around `.enter()`.)

| Parameter   | Type    | Description                                         |
| ----------- | ------- | --------------------------------------------------- |
| state       | string  | The desired state to switch-to.                     |
| curriedArgs | ...any? | Optional arguments to pass to transition callbacks. |

| Returns  | Description                                       |
| -------- | ------------------------------------------------- |
| function | A function that can change the state when called. |

<details>
<summary><code>Example</code></summary>

```js
var machine = Statebot('popup-menu', {
  chart: `
    idle -> menu-opened ->
      (item-clicked | idle)

    item-clicked -> idle
  `,
  startIn: 'menu-opened',
})

button.onclick = machine.Enter('item-clicked')
machine.currentState()
// "menu-opened"

button.onclick()
machine.currentState()
// "item-clicked"
```

</details>

---

### #️⃣ `pause()` / `resume()`

```js
machine.pause()
```

Pause the machine. `.emit()` and `.enter()` will be no-ops until the machine is `.resume()`'d.

```js
machine.resume()
```

Resume a `.pause()`'d machine.

---

### #️⃣ `reset()`

```js
machine.reset()
```

Returns the state-machine to its starting-state and clears the state-history.

All listeners will still be attached, but no events or transitions will be fired. The pause-state will be maintained.

<details>
<summary><code>Example</code></summary>

```js
var machine = Statebot('carousel', {
  chart: `
    page-1 ->
    page-2 ->
    page-3 ->
    page-4 -> page-1
  `,
})

machine.enter('page-2')
machine.reset()
machine.currentState()
// "page-1"
```

</details>
