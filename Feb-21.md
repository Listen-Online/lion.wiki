### Issues:
* From the perspective of the user, how should the tool know which translation file and swagger files to read from? Should we have a way to upload a swagger file to the tool then automatically generate a default translation file from the uploaded one?
* If we want to describe the response of each endpoint, it's tricky since endpoints can return nested schema objects
* Where should the translation files reside? Should each graphql server have their own translation file or would the be kept in the tool itself and serve all the graphql schemas from the tool
* How should the graphql schema be served?

### Thoughts
* Perhaps we can refactor graphql server code so that instead of having a graphql server for each data srouce, we have one graphql server that serves the requested schema from the client. This graphql server would contain the json file and translation files for each data source and the schema would be generated from those two files.

### Moving forward
* add functionality for deleeting a link
* improve preview graph (show link more clearly and add text over link to show what parameter is being passed)
* imporve UI
* add way to change response schema
* add way to change query description
