## Server rendering

The plan is to do a separate build that produces a UMD exposing a primary function and secondary functions.

The primary function represents the entire app, either the main component or the router. The secondary functions are a set of user defined components that can be rendered individually.

The argument to these functions will be an object, optionally containing some parameters. They will be some or all of...

 - props for the root component (unless react-router is used)
 - the initial redux store state
 - the initial mobx store state
 - the current page url (except in secondary functions)


If the project uses react-router, it'll feed the url to that. The stores will be populated, it'll do a ReactDOMServer.renderToString, and return the results.
