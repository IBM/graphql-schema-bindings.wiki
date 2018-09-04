1. Make sure you have a recent version of [Node.js](https://nodejs.org/en/) installed.
2. Install `graphql-schema-bindings` and `graphql`.

```
npm install graphql-schema-bindings graphql
```

3. Currently, the only transpiler with full decorator support is `tsc` the TypeScript transpiler. `tsc` can be used with TypeScript or JavaScript projects.

```
npm install typescript
```

4. Initialize __tsconfig.json__ for your project.

```
npx tsc --init
```

5. Modify __tsconfig.json__ to match the needs of your project. Option descriptions are available [here](https://www.typescriptlang.org/docs/handbook/tsconfig-json.html). For `graphql-schema-bindings`, the **experimentalDecorators** option should be enabled.

```json
{
  "compilerOptions": {
    "allowJs": true,
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true
  }
}
```

If you are using JavaScript then ensure that the **allowJs** option is enabled. If using TypeScript, the **emitDecoratorMetadata** option will allow you to infer `grahphql-schema-bindings` types from TypeScript type definitions.


To simplify testing, you may want to install an interpreter capable of transpiling code on the fly, such as `ts-node`.

```
npm install ts-node
```

You can then use `ts-node` in place of node or require `ts-node/register` for test utilities (e.g. mocha).

6. Create a base Query type.

__BaseQuery.js__
```javascript
import { type, field } from 'graphql-schema-bindings';
import { version } from "./package.json";

@type
export default class BaseQuery {
  @field(String)
  get version() {
    return version;
  }
}
```

7. A GraphQL server implementation is necessary to serve your schema. Let's use Apollo Server.

```
npm install apollo-server
```

8. Create your schema and server.

__app.js__
```javascript
import { ApolloServer } from 'apollo-server'
import { createSchema } from 'graphql-schema-bindings';
import BaseQuery from './BaseQuery';

const server = new ApolloServer({ schema: createSchema(BaseQuery) });
server.listen().then(({ url }) => console.log(`Server started at ${url}`));
```

9. Start the server.

```
npx ts-node app.js
```

Open the URL logged to the console to view the GraphQL server interface.