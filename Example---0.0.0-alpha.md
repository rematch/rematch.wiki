Make sure to use:
* "rematch-react": "0.0.0-alpha.2",
* "rematch-x": "0.0.0-alpha.0"

```jsx
import React from 'react'
import ReactDOM from 'react-dom'
import RematchReact from 'rematch-react'
import { init, model, dispatch, view } from 'rematch-x'

init({
  view: RematchReact
})

model({
  name: 'app',
  state: 'Hello, World',
  reduce: {
    set: (state, value) => value
  }
})

const App = view.app(({app}) =>
  <div>
    <h1>{app}</h1>
    <button onClick={() => dispatch.app.set('Hello, Mars')}>
      Hello, Mars
    </button>
  </div>
)

ReactDOM.render(<App />, document.getElementById('root'))
```