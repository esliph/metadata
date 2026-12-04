# How to migrate from reflect-metadata

This guide moves a TypeScript project from `reflect-metadata` and legacy decorators to `@esliph/metadata` and standard decorators. It assumes the project calls `Reflect.defineMetadata`, `Reflect.getMetadata` or `@Reflect.metadata` today.

The storage operations and `decorate` return the same results as `reflect-metadata` 0.2.2, so calls to them stay as they are. The steps below change what is around them.

## 1. Find the code that needs attention

Search the project for:

- reads of `design:type`, `design:paramtypes` or `design:returntype` (step 4);
- parameter decorators, such as `constructor(@Inject() logger: Logger)` (step 4);
- decorators on private members (`#name`), which the library rejects;
- class decorators that read member metadata of the class they decorate (step 5).

## 2. Replace the polyfill import

`reflect-metadata` adds methods to the global `Reflect`. This library exports its own `Reflect` and leaves the global one untouched. Remove the side-effect import and import `Reflect` in every module that uses it:

```ts
// before
import 'reflect-metadata'

// after
import { Reflect } from '@esliph/metadata'
```

A module that keeps calling `Reflect.getMetadata` without the import fails to compile, which lists every module to change.

Import the library before any decorated class is defined, for example at the top of the entry file.

## 3. Switch to standard decorators

In `tsconfig.json`, remove `experimentalDecorators` and `emitDecoratorMetadata`, or set both to `false`. Use TypeScript 5.2 or later.

## 4. Replace parameter decorators and design types

Move each parameter decorator to the method, or to the class for a constructor parameter, with `metadataParam` and the parameter position:

```ts
// before
class UserService {
  constructor(@Inject('Logger') logger: Logger) {}

  find(@Param('id') id: string) {}
}

// after
@Reflect.metadataParam(0, 'di:inject', 'Logger')
class UserService {
  constructor(logger: Logger) {}

  @Reflect.metadataParam(0, 'http:param', 'id')
  find(id: string) {}
}
```

Read them with the position as the last argument: `Reflect.getMetadata('di:inject', UserService, undefined, 0)`.

Code that resolved constructor types from `design:paramtypes` now reads dependencies the classes declare: see [Inject constructor dependencies](inject-constructor-dependencies.md).

## 5. Move member reads out of class decorator bodies

A class decorator body no longer sees the member metadata of its own class. Move those reads into `context.addInitializer`: see [Read member metadata in a class decorator](read-member-metadata-in-a-class-decorator.md).

## 6. Run the tests

Run the project's tests. Compare any remaining difference with [Differences from reflect-metadata](../reference/differences-from-reflect-metadata.md).
