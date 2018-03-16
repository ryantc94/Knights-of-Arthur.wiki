# Facebook's GraphQL

* My understanding: so if when you're making changes to a website and you need new data you need to change the REST Api to return a different form of data, GraphQL disconnects this need by asking for specific data instead having the REST api do this for you.

* GraphQL provides an alternative to REST.
* GraphQL enables declarative data fetching, allowing client to specify the data that it needs from the API.
* GraphQL is a query language and shouldn't be confused with a database language.

* Due to increases in mobile usage, GraphQL helps mitigate this by decreasing the amount of data that gets sent back and forth.

## Difference between REST Api and GraphQL
Context: You have page that displays 3 titles of a user's blog posts, and 3 followers of that user.

### Rest Api
* With REST Api you would typically have multiple endpoints, which makes sense... imagine you put it in all 1 end point to return to you the 3 titles and 3 followers and the user. Well what if on another page you needed just the user, and on another just titles. You'd probably decouple these into individual endpoints to make this more maintainable especially or have one endpoint have a lot of logic. In this way REST Api is inflexible because the data structures returned by each endpoint is hardcoded by you to return a fixed data structure. (Kinda like you going to a restaurant and getting a pre fixe instead of a la carte)
![](https://i.imgur.com/VIWd5I5.png)
* REST Api also introduces the concepts of underfetching + overfetching

#### Overfetching
* The endpoint you hit might need more than you actually need, you would probably hit an endpoint for a user for example and just need their name but get back a bunch of user info. (If you didn't want this you would need multiple endpoints to manage endpoints or very complicated and long logic?)

#### Underfetching & n+1 problem
* So under-fetching results from what I just brought up. If you have multiple endpoints to handle user info then you will have make requests to a lot of endpoints for additional data.
* The n+1 problem is that we would need to fetch user info for username and what not and then need to make another request for user followers, for example.

#### Rapid Product Iterations on the Frontend
* With REST Api a common pattern is to structure endpoints based off your views. I touched upon this in the top with one endpoint having a lot of logic. However this is very inflexible due to the potential of new data needs or under/overfetching.

### GraphQL
* With GraphQL you send a single query to GraphQL server (which would be the equivalent of an express/node server for REST?) The server will respond with the query populated with necessary data. (this is the a la carte)
![](https://i.imgur.com/uY50GHz.png)
> “Think in graphs, not endpoints.” Lessons From 4 Years of GraphQL by Lee Byron, GraphQL Co-Inventor.
* GraphQL can help with performance and data monitoring, determining which data field are no longer requested.
* GraphQL is strongly typed, using its GraphQL Schema Definition Language (SDL), this schema serves as the contract between the client and the server to define how a client can access the data.

## GraphQL Core Concepts
* GraphQL has its own type system to define the schema (model) of an API, called SDL.
```
//Name/Age are fields
//! means that this field is required
//A type can have many types
type Person {
    name: String!,
    age: Int!
    posts: [Post!]!
}
```
