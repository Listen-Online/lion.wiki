# January 27
***

## Agenda
### Swagger to GraphQL schema
* Some data sources already use GraphQL (github, NYtimes, yelp)
    * no need for GraphQL wrapper in this case, can just query the resource directly without writing any schemas
* For data sources that use REST there are two possibilities:
    * If the data source uses Swagger already, then use OpenAPI (Swagger) to graphql https://github.com/IBM/openapi-to-graphql to automate the process
    * If the data source uses REST and uses only human-readable documentation, then write the GraphQL schemas by hand (no need to write Swagger then convert to GraphQL, unnecessary extra step and adds development time)

### Swagger to GraphQL schema issues:
If the json for the Swagger has ambiguous or malformed data then will be invalid GraphQL schema
    * e.g. an empty "items" field (items : {}), doesn't know how to translate to valid GraphQL schema
    * the response data isn't well-formed( has definition to a data type that doens't exist)

The only fix for these issues is to fix the json file by hand so it can be converted to valid GraphQL schema so extra development time. However, the library does a good job overall of converting to GraphQL schema.
**Note:** We also need to consider that the front-end component for displaying the tree expects the GraphQL schema json to be in a particular format. It won't propertly if the format is wrong (i.e. some nodes may become unexpandable when they be able to expand). 

## Questions

## Next steps
I think hybrid approach is the best (i.e. try to automatically generate as many schemas as possible while manually writing GraphQL schemas if not possible). If the data source already, uses GraphQL as its API, then that saves work. Most of the time, however, REST APIs are used with non-machine readable documentation (worst case). 

Still unsure whether using the Swagger to GraphQL library will save time overall. If Swagger documenation is not written well, then there will be many issues with the GraphQL schema that will need to be handled. This might take too much time compared to writing GraphQL schemas by hand. Further testing and evaulation needs to be done.

One way to automate adding data sources is to dynamically start GraphQL servers instead of manually specifying server url and going into folder and running npm start.


