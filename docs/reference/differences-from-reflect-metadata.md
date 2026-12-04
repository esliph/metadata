# Differences from reflect-metadata

The library is compared with `reflect-metadata` 0.2.2.

## Shared operations

`defineMetadata`, `hasMetadata`, `hasOwnMetadata`, `getMetadata`, `getOwnMetadata`, `getMetadataKeys`, `getOwnMetadataKeys`, `deleteMetadata` and `decorate` return the same results for the same arguments, and throw a `TypeError` for the same invalid arguments. The thrown error is a [`ReflectMetadataException`](exceptions.md), which extends `TypeError`.

## Differences

| Behavior                                                | reflect-metadata                                                 | @esliph/metadata                                                                                                         |
| ------------------------------------------------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Access to the API                                       | `import 'reflect-metadata'` adds methods to the global `Reflect` | `import { Reflect } from '@esliph/metadata'`; the global `Reflect` is not changed                                        |
| Decorator model                                         | Legacy decorators (`experimentalDecorators`)                     | Standard decorators                                                                                                      |
| `design:type`, `design:paramtypes`, `design:returntype` | Emitted with `emitDecoratorMetadata`                             | Not emitted                                                                                                              |
| Parameter metadata from decorators                      | Parameter decorators                                             | `metadataParam` on the method or the class                                                                               |
| Member metadata read inside a class decorator body      | Readable                                                         | Not readable; see [Known limitations](known-limitations.md#member-metadata-is-not-visible-inside-a-class-decorator-body) |
| `metadata` on a private member (`#name`)                | Not applicable                                                   | Throws `PRIVATE_MEMBER_UNSUPPORTED`                                                                                      |
| Error type                                              | `TypeError`                                                      | `ReflectMetadataException`, a `TypeError` with a `code`                                                                  |

## Additions

| Addition                                                      | Reference                                            |
| ------------------------------------------------------------- | ---------------------------------------------------- |
| `parameterIndex` as the last argument of every storage method | [Metadata locations](metadata-locations.md)          |
| `metadataParam` decorator                                     | [Decorators](decorators.md#metadataparam)            |
| Separate stores with `new ReflectMetadata()`                  | [API](api.md#reflectmetadata)                        |
| `MetadataContainer` export                                    | [API](api.md#metadatacontainer)                      |
| Error codes                                                   | [Exceptions](exceptions.md#reflectmetadataerrorcode) |
