### Redux Cycle
Action Creator -> Action -> dispatch -> Reducers -> state

### Reducer
(State Version v, Action) => State Version v+1 

```
const combinedReducers = combineReducers({
reducerKey1: reducer1,
reducerKey2: reducer2
});

const reduxStore = createStore(combinedReducers);
```
### react-redux design

State-->Provider-->App-->Connect-->Component

Redux does not automatically detect action creators being called.
                        
 
