* Routing and Component Composition
* React-router lets you toggle visibility of components/pages depending on the url
* Must use <link to="/"> instead of <a href="">
* Must surround all jsx with a <Router> tag
* If path = this spot, render that component
* Import { BrowserRouter } from react-router-dom
* Import { Link } from react-router-dom
* Wrap whole <App /> with <BrowserRouter>
* Can add exact property to <Route /> tag to match only what is put in as path
* A prop with no name or value is a flag