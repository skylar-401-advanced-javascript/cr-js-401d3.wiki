**Login and Auth**
* get roles from api
* pass them into context
* set up login
* get the token
* pass it into context
* set up AuthProvider
* set up the state with login and logged in as false
* set login as function that takes in token
* set state in it with the token and set logged in to true
* wrap everything in AuthContext.provider with this.props.children inside
* set cookie with react-cookies
* cookie.save with auth and the token in login function
* cookie.remove with auth for logout function
* wrap thing to show/hide in an Auth tag
* create an auth component to hide when users aren't authorized
* verify token with jwt