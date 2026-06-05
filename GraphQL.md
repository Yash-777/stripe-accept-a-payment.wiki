#### [Learn GraphQL](https://graphql.org/learn/#learn-graphql)

Get hands-on with the fundamentals of GraphQL. Start with the basics and see how it compares to other technologies.
Then move on to best practices for designing better APIs.

[**`Getting Started with GraphQL`**](https://the-guild.dev/graphql/yoga-server/tutorial/basic/02-getting-started#getting-started-with-graphql)

To get a better understanding of how GraphQL works, you can start by [reading this tutorial about GraphQL basics ](https://graphql.org/learn/).

If you are already familiar with the basics of GraphQL, here’s a quick overview:

 * The GraphQL schema is where your GraphQL types are defined.
 * GraphQL’s types are connected using fields, and they form a graph.
 * The `Query`, `Mutation` and `Subscription` types are special since they act as an entry point to the graph.
 * The GraphQL schema acts as the data provider, and it offers a set of capabilities the consumer can use.
 * To get data from a GraphQL schema, you need to write a GraphQL operation (often referred to as query) that selects the data and fields you need.

 * [Schemas and Types](https://graphql.org/learn/schema/#scalar-types)
    <br/>The GraphQL [type system](https://spec.graphql.org/draft/#sec-Type-System) describes what data can be queried from the API. The collection of those capabilities is referred to as the service’s schema and clients can use that schema to send queries to the API that return predictable results.
    <br/>The fundamental unit of any GraphQL Schema is the type. There are **`six kinds of named type definitions`** in GraphQL, and **`two wrapping types`**.
    * [TypeDefinition](https://spec.graphql.org/draft/#TypeDefinition)
       * [ScalarTypeDefinition](https://spec.graphql.org/draft/#ScalarTypeDefinition)
       * [ObjectTypeDefinition](https://spec.graphql.org/draft/#ObjectTypeDefinition)
       * [InterfaceTypeDefinition](https://spec.graphql.org/draft/#InterfaceTypeDefinition)
       * [UnionTypeDefinition](https://spec.graphql.org/draft/#UnionTypeDefinition)
       * [EnumTypeDefinition](https://spec.graphql.org/draft/#EnumTypeDefinition)
       * [InputObjectTypeDefinition](https://spec.graphql.org/draft/#InputObjectTypeDefinition)
 * [Object types and fields](https://graphql.org/learn/schema/#object-types-and-fields)


The most basic components of a GraphQL schema are [Object types](https://spec.graphql.org/draft/#sec-Objects), which just represent a kind of object you can fetch from your service, and what fields it has. In SDL, we represent it like this:

```graphqls
type Character {
  name: String!
  appearsIn: [Episode!]!
}
```
The language is readable, but let’s go over it so that we can have a shared vocabulary:

 * `Character` is a [GraphQL Object type](https://graphql.org/learn/schema/#object-types-and-fields), meaning it’s a type with some fields. Most of the types in your schema will be Object types.
 * `name` and appearsIn are [fields](https://graphql.org/learn/schema/#object-types-and-fields) on the Character type. That means that name and appearsIn are the only fields that can appear in any part of a GraphQL query that operates on the Character type.
 * `String` is one of the built-in [Scalar types](https://graphql.org/learn/schema/#scalar-types). These are types that resolve to a single scalar value and can’t have sub-selections in the query. We’ll go over Scalar types more later.
 * `String!` means that the field is a [Non-Null type](https://graphql.org/learn/schema/#non-null), meaning the GraphQL service promises to give you a value whenever you query this field. In SDL, we represent those with an exclamation mark.  _Here, we’re using a String type and marking it as a Non-Null type by adding an exclamation mark **`(!)`** after the type name. This means that our server always expects to return a non-null value for this field, and if the resolver produces a null value, then that will trigger a GraphQL execution error, letting the client know that something has gone wrong._
 * `[Episode!]!` represents a [List type](https://graphql.org/learn/schema/#list) of Episode objects. When a `List is Non-Null`, you can always expect an array (with zero or more items) when you query the appearsIn field. In this case, since `Episode! is also Non-Null within the list`, you can always expect every item in the array to be an Episode object.

> Enum types

[Enum types](https://spec.graphql.org/draft/#sec-Enums), also known as enumeration types, are a special kind of scalar that is restricted to a particular set of allowed values. This allows you to:

 1. Validate that any arguments of this type are one of the allowed values
 2. Communicate through the type system that a field will always be one of a finite set of values

Here’s what an Enum type definition looks like in SDL:

```graphqls
enum Episode {
  NEWHOPE
  EMPIRE
  JEDI
}
```
This means that wherever we use the type Episode in our schema, we expect it to be exactly one of `NEWHOPE`, `EMPIRE`, or `JEDI`.


> **List**: Lists work in a similar way. We can use a type modifier to mark a type as a List type, which indicates that this field will return an array of that type. In SDL, this is denoted by wrapping the type in square brackets, [ and ]. It works the same for arguments, where the validation step will expect an array for that value.


List of Non-Null String types:
```graphqls
myField: [String!]
```
**`This means that the list itself can be null`**, **_but it can’t have any null members_**. For example, in JSON:
```js
myField: null // valid
myField: [] // valid
myField: ["a", "b"] // valid
myField: ["a", null, "b"] // error
```

Now, let’s say we defined a **_Non-Null List of String types_**:
```graphqls
myField: [String]!
```
**`This means that the list itself cannot be null`**, **`but it can contain null values`**:
```js
myField: null // error
myField: [] // valid
myField: ["a", "b"] // valid
myField: ["a", null, "b"] // valid
```
Lastly, you can also have a **`Non-Null List of Non-Null String types`**:
```graphqls
myField: [String!]!
```
This means that the **`list cannot be null`** and **`it cannot contain null values`**:
```js
myField: null // error
myField: [] // valid
myField: ["a", "b"] // valid
myField: ["a", null, "b"] // error
```

----

GraphQL is a query language to retrieve data from a server. _**It is an alternative to `REST`, `SOAP`, or `gRPC`.**_

If you like, you can use this [**_`pre-populated Spring Initializr link`_**](https://start.spring.io/#!type=gradle-project&language=java&platformVersion=4.0.0&packaging=jar&configurationFileFormat=properties&jvmVersion=17&groupId=com.example&artifactId=graphqlserver&name=graphqlserver&description=Demo%20project%20for%20Spring%20Boot&packageName=com.example.graphqlserver&dependencies=web,graphql) to load the correct settings.

> 1. Conceptual Framework: Why GraphQL over REST?
 * **Problem with REST**: Standard REST endpoints often cause over-fetching (returning unnecessary parameters, which strains heavy frontend elements or mobile applications) or under-fetching (requiring clients to make multiple sequential HTTP calls to assemble a single dashboard).
 * **The GraphQL Fix**: It acts as a cohesive presentation layer mapping client requirements precisely. Clients define exactly what fields they need in a single query document, and the backend resolves only those nodes.

> 2. Implementation: Mapping Schema to Code
 * The schema you provided matches your standard representation models. To hook your standard Java controllers effectively with the .graphqls file structure, you should utilize Spring's specialized structural mappings instead of native HTTP mapping annotations:

> Project Configuration Requirements
 * Dependencies: You need the `Spring for GraphQL` dependency starter added to your build system configuration.
 * Schema Location: Place your schema file inside `src/main/resources/graphql/` naming it `schema.graphqls`.

This is an example request you can send to a GraphQL server to retrieve book details:
```graphqls
query bookDetails {
  bookById(id: "book-1") {
    id
    name
    pageCount
    author {
      firstName
      lastName
    }
  }
}
```
This GraphQL request says:
 * perform a query for a book with id "book-1"
 * for the book, return id, name, pageCount and author
 * for the author, return firstName and lastName

The response is in JSON. For example:
```json
{
  "bookById": {
    "id":"book-1",
    "name":"Effective Java",
    "pageCount":416,
    "author": {
      "firstName":"Joshua",
      "lastName":"Bloch"
    }
  }
}
```

An important feature of GraphQL is that it defines a schema language, and that it is statically typed. The server knows exactly what types of objects requests can query and what fields those objects contain. Furthermore, clients can introspect the server to ask for schema details.

> `Note`: The word schema in this tutorial refers to a `"GraphQL Schema"`, which is not related to other schemas like `"JSON Schema"` or `"Database Schema"`.


Filter: Go ahead and add the filter argument definition of the type String to the Query.feed field definition within your application schema

```graphqls
type Query {
  info: String!
  feed(filterNeedle: String): [Link!]!
}
```

Open your schema definitions and adjust the Query.field field to have a skip and take argument of the Int type defined:

```graphqls
type Query {
  info: String!
  feed(filterNeedle: String, skip: Int, take: Int): [Link!]!
}
```

You can test the pagination API with the following query operation which returns the second Link from the list:

```graphqls
query {
  feed(take: 1, skip: 1) {
    id
    description
    url
  }
}
```


----
----

#### [Spring GraphQL](https://docs.spring.io/spring-graphql/reference/index.html) / [Annotated Controllers](https://docs.spring.io/spring-graphql/reference/controllers.html)

Spring for GraphQL provides an annotation-based programming model where `@Controller` components use annotations to declare handler methods with flexible method signatures to fetch the data for specific GraphQL fields. For example:

```java
@Controller
public class GreetingController {

    @QueryMapping
    public String hello() {
        return "Hello, world!";
    }

}
```

 1. Bind this method to a query, i.e. a field under the Query type.
 2. Determine the query from the method name if not declared on the annotation.

Spring for GraphQL uses `RuntimeWiring.Builder` to register the above handler method as a `graphql.schema.DataFetcher` for the query named "hello".

`@QueryMapping`, `@MutationMapping`, and `@SubscriptionMapping` are meta annotations that are themselves annotated with @SchemaMapping and have the typeName preset to `Query`, `Mutation`, or `Subscription` respectively. Effectively, these are shortcut annotations for fields under the Query, Mutation, and Subscription types respectively. For example:

```java
@Controller
public class BookController {

    @QueryMapping
    public Book bookById(@Argument Long id) {
        // ...
    }

    @MutationMapping
    public Book addBook(@Argument BookInput bookInput) {
        // ...
    }

    @SubscriptionMapping
    public Flux<Book> newPublications() {
        // ...
    }
}
```

----

#### GraphQL with Java: Tutorial with server and API examples <sup>[hasura.io/learn](https://hasura.io/learn/), [java backend](https://hasura.io/learn/graphql/backend-stack/languages/java/)</sup>

GraphQL has rapidly gained popularity in the Java ecosystem, offering a flexible and efficient alternative to traditional REST APIs. As developers seek more powerful ways to handle complex data requirements, GraphQL stands out as a robust solution for building modern APIs.

In the Java world, several libraries have emerged to support GraphQL implementation, including graphql-java, Spring for GraphQL, and Netflix DGS. These tools have made it easier for Java developers to adopt GraphQL and leverage its benefits. However, as applications grow in complexity, developers often encounter performance challenges with traditional schema first, resolver-based GraphQL approaches.

Popular Java GraphQL libraries
Several libraries have emerged to support GraphQL implementation in Java:

 * **`graphql-java`**: The most popular and low-level Java implementation of GraphQL. It provides a foundation for building GraphQL servers in Java.
 * **`Spring for GraphQL`**: Built on top of graphql-java, this library integrates GraphQL seamlessly with the Spring ecosystem, making it a natural choice for Spring developers.
 * **`Netflix DGS`**: Developed by Netflix, DGS (Domain Graph Service) framework provides a GraphQL server implementation with a focus on ease of use and developer productivity.

> Integrating GraphQL into Spring Boot Applications

Spring for GraphQL, an official project from the Spring team, provides seamless integration of GraphQL into Spring Boot applications. Here's how you can get started:

 1. Add Dependencies: Include the necessary dependencies in your `pom.xml` or `build.gradle` file:
```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-graphql</artifactId>
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```
 2. Define Your Schema: Create a GraphQL schema file (e.g., `schema.graphqls`) in your resources folder:
```graphqls
type Query {
  books: [Book]
  book(id: ID!): Book
}

type Book {
  id: ID!
  title: String!
  author: Author!
}

type Author {
  id: ID!
  name: String!
}
```
 3. Implement Resolvers: Create resolver classes to handle GraphQL queries:
```java
@Controller
public class BookController {
  @Autowired
  private BookService bookService;

  @QueryMapping
  public List<Book> books() {
    return bookService.getAllBooks();
  }

  @QueryMapping
  public Book book(@Argument String id) {
    return bookService.getBookById(id);
  }

  @SchemaMapping
  public Author author(Book book) {
    return bookService.getAuthorForBook(book);
  }
}
```
