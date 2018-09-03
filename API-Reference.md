### createSchema(queryType, mutationType?): GraphQLSchema

Create a portable GraphQLSchema instance. This schema can usually be consumed by any GraphQL tool or library.

**queryType** The type to use as the root Query.

**mutationType** The type to use as the root Mutation.

```javascript
const schema = createSchema(Query, Mutation);
const server = new ApolloServer({ schema });
server.listen();
```

***

### createEnum(name, target): target

Enums are usually created automatically; however, the name will be generated as TypeName + FieldName + 'Enum' for the first instance referencing the enum. This may not match the name in the code so you can call this function directly to define the enum before it is used.

```javascript
const ActionTypes = createEnum('ActionTypes', {
  Get: 'get',
  Put: 'put',
  Delete: 'delete',
});

...

@field(ActionTypes)
get actionType() {
  return ActionTypes.Get;
}
```

Example of automatically created Enum type:

```javascript
class MyType {
  @field({ Get: 'get', Put: 'put' }) // Exports enum: MyTypeActionTypeEnum
  get actionType() {
    return 'get';
  }
}
```

***

### @arg(accepts?)

Mark a method argument as a GraphQL argument. If using TypeScript, the input argument can be inferred from the type declaration (when emitDecoratorMetadata is true in tsconfig).

**accepts** The input type for this argument. Can be a single type, an array with a single type, or a function that returns a single type or array.

single type
```javascript
@field(Resource)
getResource(@arg(ID) id) {
  return this.context.model.getResource(id);
}
```

array type
```javascript
@field([Resource])
getResources(@arg([ID]) ids = []) {
  return ids.map(id => this.getResource(id));
}
```

thunk type
```javascript
import NewResourceInput from './NewResourceInput';

...

@field(NewResource)
createResource(@arg(() => NewResourceInput) input) {
  return this.context.model.createResource(input);
}
```

Resolution of thunk types is deferred to allow circular dependencies in the code.

***

### @context

Mark a field on the type or an argument in a method to attach the context to. The context will be bound when a field on the type is resolved by GraphQL.

```javascript
@type
class MyType {
  @context context;

  @field(String)
  get name() {
    return this.context.getName(this.id);
  }
}
```

```javascript
@field(String)
name(@context context) {
  context.getName(this.id);
}
```

If you need to access a field programmatically outside of GraphQL field resolution then the context should be assigned programmatically.

```javascript
@type
class MyType {
  @context context;

  @field(String)
  get name() {
    return this.context.getName(this.id);
  }

  constructor(data, context) {
    this.data = data;
    this.context = context;
  }
}

...

getNameOf(data) {
  const myType = new MyType(data, this.context);
  return myType.name;
}
```

***

### @defaultValue(value)

Provide a default value for a method argument provided by GraphQL. This is only necessary if you want to expose this default value as metadata (e.g. in graphiQL). This does not work to provide defaults for input types.

```javascript
resources(@arg(Sort) @defaultValue("Name") sort) {
  return this.context.model.getResources(sort);
}
```

***

### @deprecated(reason)

Mark the field as deprecated. This adds metadata to a field to signal that the field will eventually become unavailable. 

**reason** string reason for deprecation or message. Can use this to indicate alternative non-deprecated fields.

```javascript
@deprecated(`Use firstName, lastName, and fullName instead.`)
@field(String)
get name() {
  return `${this.firstName} ${this.lastName}`;
}
```

***

### @description(text)

Set the description metadata for a field or type.

```javascript
@type
@description("A Twitter tweet")
class Tweet {
  @field(String)
  @description("The message text of the tweet.")
  get text() {
    return this.data.text;
  }
}
```

***

### @field(typeRef?)

Marks a class method or property as a field to be exported by GraphQL. The type reference indicates the type returned by this field. The type can be an output type annotated with the `@type` decorator. The type can also be one of the basic types provided by this library: String, Int, Float, Boolean, or ID. The type can also be a native type: Boolean, String, or Number (Float). The type can also be an array of values indicated by the following syntax: `[Type]` (e.g. an array of numbers is annotated as `@field([Number])`). In some cases a type reference may not be immediately available, such as in the loading of circular dependencies. In these cases the return type should be wrapped in a nameless function to indicate that the type should be resolved later (e.g. `@field(() => MyType)`)

**typeRef** a class, array, or nameless function returning a class or array.

```javascript
@type
class User extends Type {
  @field(ID)
  get id() {
    return this.data.id_str;
  }

  @field(() => [Tweet])
  timeline() {
    return this.context.getTimeline(this.id);
  }
}
```

***

### @input

Mark the class as an input type. Input types can be used as argument types or as fields of other input types.

Note that the value provided to the argument is an object that matches the structure defined by the input types rather than an instance of the input type. It is recommended to construct an instance of the input type based on the input object.

```javascript
@input
class PaginationInput {
  @field(String) id;
  @field(Number) limit;

  constructor({ id, limit }) {
    this.id = id;
    this.limit = limit;
  }
}

const Sort = createEnum('Sort', { Name: 'name' });

@input
class QueryResourcesInput {
  @field(Sort) sort;
  @field(PaginationInput) pagination;

  constructor({ sort, pagination }) {
    this.sort = sort;
    this.pagination = new PaginationInput(pagination);
  }
}

...

@field([Resource])
resources(@arg(QueryResourcesInput) input) {
  return this.context.getResources(new QueryResourcesInput(input));
}
```

***

### @required

Mark the argument or input field as required.

```javascript
getResource(@arg(ID) @required id) {
  return this.context.getResource(id);
}
```

***

### @scalar

Mark the class as a scalar type definition. A scalar type should have two static methods: `parseValue` and `serialize`. These should match the implementations for [GraphQL custom scalars](https://graphql.org/graphql-js/type/#graphqlscalartype).

Scalar types can be used as input and output types.

```javascript
@scalar
class Stringified {
  static serialize(data) {
    return JSON.stringify(data);
  }

  static parseValue(str) {
    return JSON.parse(str);
  }
}
```

***

### @type

Mark the class as a GraphQL output type. Output types can be returned by other type fields. The root types (Query and Mutation) are annotated with the `@type` decorator as well.

```javascript
@type
class Query {
  @field(Boolean)
  get isAlive() {
    return true;
  }
}
```
