# Facebook's GraphQL

* My understanding: so if when you're making changes to a website and you need new data you need to change the REST Api to return a different form of data, GraphQL disconnects this need by asking for specific data instead having the REST api do this for you.

* GraphQL provides an alternative to REST.
* GraphQL enables declarative data fetching, allowing client to specify the data that it needs from the API.
* GraphQL is a query language and shouldn't be confused with a database language.

* Due to increases in mobile usage, GraphQL helps mitigate this by decreasing the amount of data that gets sent back and forth.

## Difference between REST Api and GraphQL
Context: You have page that displays 3 titles of a user's blog posts, and 3 followers of that user.

### Rest Api
* With REST Api you would typically have multiple endpoints, which makes sense... imagine you put it in all 1 end point to return to you the 3 titles and 3 followers and the user. Well what if on another page you needed just the user, and on another just titles. You'd probably decouple these into individual endpoints to make this more maintainable especially. In this way REST Api is inflexible because the data structures returned by each endpoint is hardcoded by you to return a fixed data structure. (Kinda like you going to a restaurant and getting a pre fixe instead of a la carte)
![](https://i.imgur.com/VIWd5I5.png)
* REST Api also introduces the concepts of underfetching + overfetching

#### Overfetching



### GraphQL
* With GraphQL you send a single query to GraphQL server (which would be the equivalent of an express/node server for REST?) The server will respond with the query populated with necessary data. (this is the a la carte)
![](https://i.imgur.com/uY50GHz.png)
> “Think in graphs, not endpoints.” Lessons From 4 Years of GraphQL by Lee Byron, GraphQL Co-Inventor.



