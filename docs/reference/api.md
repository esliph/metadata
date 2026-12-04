# API

Every name is exported from the package root:

```ts
import { Reflect, ReflectMetadata, MetadataContainer, decorate } from '@esliph/metadata'
```

| Export                                                                                          | Kind                       | Section                                 |
| ----------------------------------------------------------------------------------------------- | -------------------------- | --------------------------------------- |
| `Reflect`                                                                                       | `ReflectMetadata` instance | [Reflect](#reflect)                     |
| `ReflectMetadata`                                                                               | class                      | [ReflectMetadata](#reflectmetadata)     |
| `decorate`                                                                                      | function                   | [decorate](#decorate)                   |
| `MetadataContainer`                                                                             | class                      | [MetadataContainer](#metadatacontainer) |
| `MetadataTarget`, `MetadataKey`, `MetadataValue`, `PropertyKey`                                 | types                      | [Types](#types)                         |
| `ReflectMetadataException`, `InvalidTargetReflectMetadataException`, `ReflectMetadataErrorCode` | classes, enum              | [Exceptions](exceptions.md)             |

## Reflect

```ts
const Reflect: ReflectMetadata
```

The global store, created when the package loads. Importing it hides the native `Reflect` in the importing module. `import { Reflect as Metadata } from '@esliph/metadata'` keeps both.

## ReflectMetadata

```ts
class ReflectMetadata {
  constructor()
}
```

A metadata store. Each instance has its own storage.

### Common parameters

| Parameter        | Type                                   | Description                                                                                         |
| ---------------- | -------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `key`            | `any`                                  | Metadata key. Keys are compared like `Map` keys.                                                    |
| `target`         | `Function \| Object`                   | The object that holds the metadata, used as given. See [Metadata locations](metadata-locations.md). |
| `propertyKey`    | `string \| symbol \| number`, optional | Member name. A number becomes a string: `1` and `'1'` are the same member.                          |
| `parameterIndex` | `number`, optional, last argument      | Zero-based parameter position. Without `propertyKey`, a constructor parameter.                      |

Every storage method throws [`InvalidTargetReflectMetadataException`](exceptions.md#invalidtargetreflectmetadataexception) when `target` is not an object or a function.

The examples use these classes:

```ts
import { Reflect } from '@esliph/metadata'

class UserService {}
class AdminService extends UserService {}
```

### defineMetadata

```ts
defineMetadata(key: MetadataKey, value: MetadataValue, target: MetadataTarget, propertyKey?: PropertyKey, parameterIndex?: number): void
```

Stores `value` under `key` at the location and replaces any previous value. `undefined` is stored as a value.

```ts
Reflect.defineMetadata('role', 'service', UserService)
```

### getMetadata

```ts
getMetadata(key: MetadataKey, target: MetadataTarget, propertyKey?: PropertyKey, parameterIndex?: number): any
```

Returns the value of `key` at the location. When the location does not hold `key`, returns the value at the first level of the prototype chain that holds it, or `undefined` when no level does. A key stored with the value `undefined` ends the search.

```ts
Reflect.getMetadata('role', AdminService) // 'service'
```

### getOwnMetadata

```ts
getOwnMetadata(key: MetadataKey, target: MetadataTarget, propertyKey?: PropertyKey, parameterIndex?: number): any
```

Returns the value of `key` at the location, or `undefined`. Does not read the prototype chain.

```ts
Reflect.getOwnMetadata('role', AdminService) // undefined
```

### hasMetadata

```ts
hasMetadata(key: MetadataKey, target: MetadataTarget, propertyKey?: PropertyKey, parameterIndex?: number): boolean
```

Returns `true` when the location or any level of its prototype chain holds `key`, with any value, `undefined` included.

```ts
Reflect.hasMetadata('role', AdminService) // true
```

### hasOwnMetadata

```ts
hasOwnMetadata(key: MetadataKey, target: MetadataTarget, propertyKey?: PropertyKey, parameterIndex?: number): boolean
```

Returns `true` when the location holds `key`, with any value, `undefined` included.

```ts
Reflect.hasOwnMetadata('role', AdminService) // false
```

### getMetadataKeys

```ts
getMetadataKeys(target: MetadataTarget, propertyKey?: PropertyKey, parameterIndex?: number): any[]
```

Returns the keys at the location in insertion order, followed by the keys of each level of the prototype chain. Each key appears once.

```ts
Reflect.defineMetadata('scope', 'admin', AdminService)

Reflect.getMetadataKeys(AdminService) // ['scope', 'role']
```

### getOwnMetadataKeys

```ts
getOwnMetadataKeys(target: MetadataTarget, propertyKey?: PropertyKey, parameterIndex?: number): any[]
```

Returns the keys at the location, in insertion order.

```ts
Reflect.getOwnMetadataKeys(AdminService) // ['scope']
```

### deleteMetadata

```ts
deleteMetadata(key: MetadataKey, target: MetadataTarget, propertyKey?: PropertyKey, parameterIndex?: number): boolean
```

Removes `key` from the location and returns `true`, or returns `false` when the location does not hold `key`. Other levels of the prototype chain are not changed.

```ts
Reflect.deleteMetadata('scope', AdminService) // true
Reflect.deleteMetadata('scope', AdminService) // false
```

### decorate

The method form of the [`decorate`](#decorate) function. Same signatures and behavior.

### metadata

```ts
metadata(metadataKey: MetadataKey, metadataValue: MetadataValue): (value: unknown, context: DecoratorContext) => void
```

Returns a decorator that stores `metadataValue` under `metadataKey` in this store. See [Decorators](decorators.md#metadata).

### metadataParam

```ts
metadataParam(parameterIndex: number, metadataKey: MetadataKey, metadataValue: MetadataValue): (value: unknown, context: ClassDecoratorContext | ClassMethodDecoratorContext) => void
```

Returns a decorator that stores `metadataValue` under `metadataKey` for a parameter, in this store. See [Decorators](decorators.md#metadataparam).

## decorate

```ts
function decorate(decorators: ClassDecorator[], target: Function): Function
function decorate(decorators: (PropertyDecorator | MethodDecorator)[], target: Object, propertyKey: PropertyKey, attributes?: PropertyDescriptor | null): PropertyDescriptor | undefined
```

Calls legacy-style decorators as plain functions, from the last to the first. Works without `experimentalDecorators`.

| Form   | Each decorator receives             | A return value other than `null` or `undefined` | Returns              |
| ------ | ----------------------------------- | ----------------------------------------------- | -------------------- |
| Class  | the current target                  | must be a function; replaces the target         | the final target     |
| Member | `(target, propertyKey, descriptor)` | must be an object; replaces the descriptor      | the final descriptor |

The member form is selected when `propertyKey` is not `undefined`. `null` attributes are treated as `undefined`. Invalid arguments throw a [`ReflectMetadataException`](exceptions.md#reflectmetadataerrorcode).

```ts
import { decorate } from '@esliph/metadata'

const calls: string[] = []

decorate([() => void calls.push('first'), () => void calls.push('second')], UserService)

calls // ['second', 'first']
```

## MetadataContainer

```ts
class MetadataContainer {
  constructor()
}
```

The storage of a `ReflectMetadata`. It has the storage methods of `ReflectMetadata` (`defineMetadata`, `getMetadata`, `getOwnMetadata`, `hasMetadata`, `hasOwnMetadata`, `getMetadataKeys`, `getOwnMetadataKeys`, `deleteMetadata`), with the same signatures and behavior, and no decorators.

```ts
import { MetadataContainer } from '@esliph/metadata'

const container = new MetadataContainer()

container.defineMetadata('role', 'service', UserService)
container.getMetadata('role', UserService) // 'service'
```

It also has `enqueueDecoratorRecord(metadataObject, record)`, which the decorators of `ReflectMetadata` call. See [Storage model](internals/storage-model.md#decorator-records-and-the-drain).

## Types

| Type             | Definition                   |
| ---------------- | ---------------------------- |
| `MetadataTarget` | `Function \| Object`         |
| `MetadataKey`    | `any`                        |
| `MetadataValue`  | `unknown`                    |
| `PropertyKey`    | `string \| symbol \| number` |

Importing `PropertyKey` hides the built-in TypeScript `PropertyKey` in the importing module.
