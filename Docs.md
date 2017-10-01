```js
import { model } from 'rematch'

model({
  name: 'count',
  state: 0,
  reduce: {
    increment: state => state + 1
    incrementBy: (state, amount) => state + amount
  },
  effect: {
    delayedIncrement: async () => {
      await Promise.resolve()
    }   
  }
})

```