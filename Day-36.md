**Redux**
* redux.provider with store = {thing}
* store is what keeps track of state
* create store()
* store controls state
* Reducer instead of setState
* (reducer) state + action = next
* then dispatch actions
* must have reducer to make a store
* must import createStore from redux
* export createStore(reducer)
* wrap app in provider after importing it from react-redux
* set up initial state in the reducer
* need mapStateToProps and mapDispatchToProps in component
* mapStateToProps sends state as props to the store and can be used elsewhere
* mapDispatchToProps sends dispatch as props to the store and can be used elsewhere