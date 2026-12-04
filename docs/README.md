# @esliph/metadata documentation

The documentation follows [Diátaxis](https://diataxis.fr). Each page has one purpose: teach, guide a task, describe the machinery or explain it.

## Tutorials

Lessons for a first contact with the library.

- [Getting started](tutorials/getting-started.md): build a route table from decorated controller classes.

## How-to guides

Steps for a specific task, for readers who already use the library.

- [Create custom decorators](how-to/create-custom-decorators.md)
- [Read member metadata in a class decorator](how-to/read-member-metadata-in-a-class-decorator.md)
- [Inject constructor dependencies](how-to/inject-constructor-dependencies.md)
- [Isolate metadata in separate stores](how-to/isolate-metadata.md)
- [Handle errors from the library](how-to/handle-errors.md)
- [Migrate from reflect-metadata](how-to/migrate-from-reflect-metadata.md)

## Reference

Facts to look up while working.

- [API](reference/api.md): `Reflect`, `ReflectMetadata`, `decorate`, `MetadataContainer` and the exported types.
- [Decorators](reference/decorators.md): `metadata` and `metadataParam`.
- [Metadata locations](reference/metadata-locations.md): what `target`, `propertyKey` and `parameterIndex` select, and the lookup order.
- [Exceptions](reference/exceptions.md): exception classes and error codes.
- [Requirements](reference/requirements.md): TypeScript, Node.js, package format and global side effects.
- [Differences from reflect-metadata](reference/differences-from-reflect-metadata.md)
- [Known limitations](reference/known-limitations.md)

## Explanation

Background on why the library behaves as it does.

- [About metadata lookup](explanation/metadata-lookup.md): objects as addresses, inheritance and the absence of a cache.
- [About decorator metadata](explanation/decorator-metadata.md): standard decorators, decorator records and the class decorator window.

## For contributors

- [Contributing](../CONTRIBUTING.md): set up, run the checks, open a pull request and release.
- [Architecture overview](explanation/architecture/overview.md): layers, modules, the path of a call and the build.
- [Design decisions](explanation/architecture/design-decisions.md): the choices that shape the library, with their trade-offs.
- [Storage model](reference/internals/storage-model.md): data structures, operations and invariants of `MetadataContainer`.
