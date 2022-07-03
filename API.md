# `statebot` 🤖 docs

```js
import { Statebot, isStatebot, routeIsPossible, assertRoute } from 'statebot'
```

## Hitchers

### `performTransitions(transitions)`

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

### `onTransitions(transitions)`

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

### `onEvent(name, cb)`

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

### `on*(name, cb)`

- A range of convenience methods for adding listeners.

| Transition    | Description                                                                                               |
| ------------- | --------------------------------------------------------------------------------------------------------- |
| `onEntering`  | Adds a listener that runs a callback immediately BEFORE the specified-state becomes the current one.      |
| `onEntered`   | Adds a listener that runs a callback immediately AFTER the specified-state becomes the current one.       |
| `onExiting`   | Adds a listener that runs a callback immediately BEFORE the specified-state is no longer the current one. |
| `onExited`    | Adds a listener that runs a callback immediately AFTER the specified-state is no longer the current one.  |
| `onSwitching` | Adds a listener that runs a callback immediately before ANY state-change.                                 |
| `onSwitched`  | Adds a listener that runs a callback immediately after ANY state-change.                                  |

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

### canTransitionTo()

### statesAvailableFromHere()

### peek()

### currentState()

### previousState()

### history()

### inState()

### InState()

### info()

### inspect()

### name()

### paused()

## Actions

### emit()

### Emit()

### enter()

### Enter()

### pause()

### resume()

### reset()
