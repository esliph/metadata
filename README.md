# @esliph/metadata

Read and write metadata on classes, members and parameters, with standard TypeScript decorators and no runtime dependencies. A replacement for [`reflect-metadata`](https://www.npmjs.com/package/reflect-metadata) that does not modify the global `Reflect`.

```ts
import { Reflect } from '@esliph/metadata'

@Reflect.metadata('role', 'service')
class UserService {
  @Reflect.metadata('route', '/users')
  @Reflect.metadataParam(0, 'param', 'id')
  find(id: string) {}
}

Reflect.getMetadata('role', UserService) // 'service'
Reflect.getMetadata('route', UserService.prototype, 'find') // '/users'
Reflect.getMetadata('param', UserService.prototype, 'find', 0) // 'id'
```

## Features

- Metadata on classes, methods, fields, getters, setters, `accessor` fields and method or constructor parameters.
- The results of `reflect-metadata` 0.2.2 for `defineMetadata`, `hasMetadata`, `hasOwnMetadata`, `getMetadata`, `getOwnMetadata`, `getMetadataKeys`, `getOwnMetadataKeys`, `deleteMetadata` and `decorate`.
- Inheritance: `getMetadata`, `hasMetadata` and `getMetadataKeys` follow the prototype chain. The `Own` variants do not.
- Standard decorators (`experimentalDecorators: false`), with parameter metadata through `metadataParam`.
- Decorator metadata is readable as soon as the class is defined, without an instance.
- Separate stores with `new ReflectMetadata()`.
- Metadata does not keep its target alive.

## Installation

```bash
npm install @esliph/metadata
```

Requires TypeScript 5.2 or later for the decorators, and Node.js 22 or later. See [Requirements](docs/reference/requirements.md).

`import { Reflect } from '@esliph/metadata'` hides the native `Reflect` in that module. Rename it, as in `import { Reflect as Metadata } from '@esliph/metadata'`, when the module also needs the native one.

## Documentation

| Section                                              | Contents                                                                                 |
| ---------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| [Getting started](docs/tutorials/getting-started.md) | Tutorial: build a route table with decorators.                                           |
| [How-to guides](docs/README.md#how-to-guides)        | Custom decorators, dependency injection, separate stores, errors, migration.             |
| [Reference](docs/README.md#reference)                | API, decorators, metadata locations, exceptions, requirements, differences, limitations. |
| [Explanation](docs/README.md#explanation)            | Metadata lookup and decorator metadata.                                                  |

Coming from `reflect-metadata`? Start with [Migrate from reflect-metadata](docs/how-to/migrate-from-reflect-metadata.md).

## Known limitations

- Member metadata is not readable inside a class decorator body. Read it in `context.addInitializer`.
- A class decorator that returns an unrelated class drops the class metadata written to the original.
- A decorated class created inside a class decorator loses its member metadata.

[Known limitations](docs/reference/known-limitations.md) gives an example and a workaround for each.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) before you open an issue or a pull request. Everyone who takes part follows the [Code of Conduct](CODE_OF_CONDUCT.md). Report vulnerabilities as described in [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE)
