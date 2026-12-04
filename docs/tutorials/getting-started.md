# Getting started: build a route table with decorators

In this tutorial we will build a small Node.js program that marks controller classes with decorators and turns them into a route table. At the end, the program prints every route of two controllers, with the handler method and the names of its parameters, all read back from metadata.

We need Node.js 22 or later and npm. No previous knowledge of decorators or metadata is needed.

## 1. Create the project

Create a folder and install the library and TypeScript:

```bash
mkdir routes-demo
cd routes-demo
npm init -y
npm install @esliph/metadata@3 typescript
```

Create `tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "commonjs",
    "strict": true,
    "rootDir": "src",
    "outDir": "dist"
  },
  "include": ["src"]
}
```

The file does not set `experimentalDecorators`. The library works with the standard decorators that TypeScript uses by default.

Check the compiler version:

```bash
npx tsc --version
```

The version is 5.2 or later.

## 2. Mark a class

Create `src/decorators.ts` with our first decorator. It stores the route prefix of a controller:

```ts
import { Reflect } from '@esliph/metadata'

export function Controller(prefix: string) {
  return Reflect.metadata('http:prefix', prefix)
}
```

`Reflect` is the library's metadata store, imported from `@esliph/metadata`.

Create `src/users.controller.ts` and apply the decorator:

```ts
import { Controller } from './decorators'

@Controller('/users')
export class UsersController {
  list() {
    return ['ada', 'linus']
  }

  find(id: string) {
    return `user ${id}`
  }
}
```

Create `src/main.ts`, which reads the prefix back:

```ts
import { Reflect } from '@esliph/metadata'

import { UsersController } from './users.controller'

console.log(Reflect.getMetadata('http:prefix', UsersController))
```

Compile and run:

```bash
npx tsc
node dist/main.js
```

The output is:

```
/users
```

The program never creates a `UsersController`. The value was stored when the class was defined.

## 3. Mark the methods and a parameter

Add two decorators to `src/decorators.ts`, below `Controller`:

```ts
export function Get(path: string) {
  return Reflect.metadata('http:get', path)
}

export function Param(index: number, name: string) {
  return Reflect.metadataParam(index, 'http:param', name)
}
```

`Get` stores the path of a route. `Param` names a parameter of a method: the first argument is the position of the parameter, starting at `0`.

Apply them in `src/users.controller.ts`:

```ts
import { Controller, Get, Param } from './decorators'

@Controller('/users')
export class UsersController {
  @Get('/')
  list() {
    return ['ada', 'linus']
  }

  @Get('/:id')
  @Param(0, 'id')
  find(id: string) {
    return `user ${id}`
  }
}
```

Add two lines to `src/main.ts`:

```ts
console.log(Reflect.getMetadata('http:get', UsersController.prototype, 'find'))
console.log(Reflect.getMetadata('http:param', UsersController.prototype, 'find', 0))
```

Compile and run again. The output is:

```
/users
/:id
id
```

Method metadata is read from `UsersController.prototype` with the method name. Parameter metadata adds the parameter position as the last argument.

## 4. Build the route table

Create `src/routes.ts`. It reads the prefix of a controller, goes through the methods of its prototype and keeps the methods that have a path:

```ts
import { Reflect } from '@esliph/metadata'

export type Route = { path: string; method: string; params: string[] }

export function buildRoutes(controller: Function): Route[] {
  const prefix = Reflect.getMetadata('http:prefix', controller) as string
  const prototype = controller.prototype

  const routes: Route[] = []
  for (const method of Object.getOwnPropertyNames(prototype)) {
    const path = Reflect.getMetadata('http:get', prototype, method) as string | undefined
    if (path === undefined) continue

    const params = Array.from({ length: prototype[method].length }, (_, index) => Reflect.getMetadata('http:param', prototype, method, index) as string)
    routes.push({ path: prefix + path, method, params })
  }

  return routes
}
```

Replace the content of `src/main.ts`:

```ts
import { buildRoutes } from './routes'
import { UsersController } from './users.controller'

console.log(buildRoutes(UsersController))
```

Compile and run. The output is:

```
[
  { path: '/users/', method: 'list', params: [] },
  { path: '/users/:id', method: 'find', params: [ 'id' ] }
]
```

## 5. Add a second controller

Create `src/health.controller.ts`:

```ts
import { Controller, Get } from './decorators'

@Controller('/health')
export class HealthController {
  @Get('/')
  check() {
    return 'ok'
  }
}
```

Replace the content of `src/main.ts` once more:

```ts
import { HealthController } from './health.controller'
import { buildRoutes } from './routes'
import { UsersController } from './users.controller'

for (const controller of [UsersController, HealthController]) {
  console.log(buildRoutes(controller))
}
```

Compile and run. The output is:

```
[
  { path: '/users/', method: 'list', params: [] },
  { path: '/users/:id', method: 'find', params: [ 'id' ] }
]
[ { path: '/health/', method: 'check', params: [] } ]
```

`buildRoutes` did not change. The new controller carries its routes in its own metadata.

## What we built

We wrote three decorators and used them on two controllers: on the class, on its methods and on a method parameter. Then we read all of it back to build a route table, without creating an instance.

## Next steps

- [Create custom decorators](../how-to/create-custom-decorators.md): pair each decorator with a reader and accumulate values.
- [Metadata locations](../reference/metadata-locations.md): where each kind of metadata is stored and how to read it.
- [About decorator metadata](../explanation/decorator-metadata.md): why the metadata exists before any instance.
