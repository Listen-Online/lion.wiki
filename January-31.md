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

The only fix for these issues is to fix the json file by hand so it can be converted to valid GraphQL schema -> extra development time



## Check In

## Questions

## Next steps
