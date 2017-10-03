# Count
## 1. `init`
```js
import { init } from 'rematch'
init()
```
## 2. `model`
```js
import { model } from 'rematch'
model({
  name: 'count',
  state: 0,
  reduce: {
    up: state => state + 1
  }
})
```
## 3. `connect`
```jsx
import react from 'react'
import { render } from 'react-dom'
import { Provider, connect } from 'react-redux'
import { store, action } from 'rematch'

const Component = ({ value, onClick }) => (
  <button onClick={onClick}>{value}</button>
)

const ConnectedComponent = connect(state=> ({
  value: state.count,
  onClick: () => action.count.up()
}))(Component)

const App = () => (
  <Provider store={store}>
    <ConnectedComponent />
  </Provider>
)
render(<App />, document.getElementById('root'))


```