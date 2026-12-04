# How to inject constructor dependencies

This guide shows how to record the dependencies of a class and create it with them. Standard decorators do not emit `design:paramtypes`, so a dependency injector reads dependencies that the class declares explicitly.

## Declare the dependencies as a list on the class

Store the dependency classes, in constructor order, as one value on the class:

```ts
import { Reflect } from '@esliph/metadata'

const DEPENDENCIES = 'di:dependencies'

export function Injectable(...dependencies: Function[]) {
  return Reflect.metadata(DEPENDENCIES, dependencies)
}

export function create<T>(type: new (...args: any[]) => T): T {
  const dependencies = (Reflect.getMetadata(DEPENDENCIES, type) as (new () => unknown)[] | undefined) ?? []

  return new type(...dependencies.map(dependency => create(dependency)))
}
```

Declare the dependencies before the class that uses them, and list them in the decorator:

```ts
class Logger {}
class Database {}

@Injectable(Logger, Database)
class UserService {
  constructor(
    readonly logger: Logger,
    readonly database: Database
  ) {}
}

const service = create(UserService)

service.logger instanceof Logger // true
```

`getMetadata` follows inheritance: a subclass without its own decorator receives the dependencies of its parent. Use `getOwnMetadata` in `create` to require a decorator on every class.

## Declare a token for each parameter

When a dependency is not a class, such as a configuration object, name each constructor parameter with `metadataParam` and read the names by position:

```ts
import { Reflect } from '@esliph/metadata'

const INJECT = 'di:inject'

export function Inject(index: number, token: string) {
  return Reflect.metadataParam(index, INJECT, token)
}

const providers = new Map<string, unknown>([['config', { url: 'postgres://localhost/app' }]])

export function createWithTokens<T>(type: new (...args: any[]) => T): T {
  const tokens = Array.from({ length: type.length }, (_, index) => Reflect.getMetadata(INJECT, type, undefined, index) as string)

  return new type(...tokens.map(token => providers.get(token)))
}

@Inject(0, 'config')
class Connection {
  constructor(readonly config: { url: string }) {}
}

createWithTokens(Connection).config.url // 'postgres://localhost/app'
```

`metadataParam` on a class names a constructor parameter. Read it with `undefined` as the member name and the position as the last argument.

`type.length` counts the parameters before the first one with a default value or a rest parameter. Store the parameter count as metadata when a constructor has such parameters.

## Related

- [Migrate from reflect-metadata](migrate-from-reflect-metadata.md): the other changes that come with standard decorators.
- [Metadata locations](../reference/metadata-locations.md): the constructor parameter location.
