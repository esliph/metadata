# Decorators

`metadata` and `metadataParam` are methods of every `ReflectMetadata`, the global `Reflect` included. A decorator writes to the store whose method created it. They are standard decorators: see [Requirements](requirements.md) for the compiler settings.

The examples use `import { Reflect } from '@esliph/metadata'`.

## metadata

```ts
metadata(metadataKey: MetadataKey, metadataValue: MetadataValue): (value: unknown, context: DecoratorContext) => void
```

Stores `metadataValue` under `metadataKey` for the decorated class or member.

| Applied to                                         | Stored on         | Read with                                   |
| -------------------------------------------------- | ----------------- | ------------------------------------------- |
| Class                                              | The class         | `getMetadata(key, Class)`                   |
| Static method, field, accessor, getter or setter   | The class         | `getMetadata(key, Class, 'name')`           |
| Instance method, field, accessor, getter or setter | `Class.prototype` | `getMetadata(key, Class.prototype, 'name')` |

```ts
@Reflect.metadata('role', 'service')
class UserService {
  @Reflect.metadata('column', 'user_name')
  name = ''

  @Reflect.metadata('cache', true)
  static create() {
    return new UserService()
  }
}

Reflect.getMetadata('role', UserService) // 'service'
Reflect.getMetadata('cache', UserService, 'create') // true
Reflect.getMetadata('column', UserService.prototype, 'name') // 'user_name'
```

## metadataParam

```ts
metadataParam(parameterIndex: number, metadataKey: MetadataKey, metadataValue: MetadataValue): (value: unknown, context: ClassDecoratorContext | ClassMethodDecoratorContext) => void
```

Stores `metadataValue` under `metadataKey` for the parameter at position `parameterIndex`, counted from `0`. Applies to a class, for a constructor parameter, and to a method. Applying it to a field or an accessor is a compile error.

| Applied to      | Parameter of    | Stored on         | Read with                                          |
| --------------- | --------------- | ----------------- | -------------------------------------------------- |
| Class           | The constructor | The class         | `getMetadata(key, Class, undefined, index)`        |
| Static method   | That method     | The class         | `getMetadata(key, Class, 'name', index)`           |
| Instance method | That method     | `Class.prototype` | `getMetadata(key, Class.prototype, 'name', index)` |

```ts
@Reflect.metadataParam(0, 'inject', 'Logger')
class UserService {
  constructor(logger: unknown) {}

  @Reflect.metadataParam(0, 'param', 'id')
  find(id: string) {}
}

Reflect.getMetadata('inject', UserService, undefined, 0) // 'Logger'
Reflect.getMetadata('param', UserService.prototype, 'find', 0) // 'id'
```

## Behavior of both decorators

- The metadata is readable once the class definition completes. No instance is needed, and creating instances writes nothing.
- A static member and an instance member with the same name have separate metadata.
- With several decorators for the same key on one declaration, the topmost decorator's value is stored.
- A subclass reads the metadata of its parent through `getMetadata`. `getOwnMetadata` on the subclass returns `undefined`.
- A `defineMetadata` or `deleteMetadata` call on the same location replaces or removes the decorator's value. The decorator does not write it again.
- Inside the body of a class decorator, the member metadata of the same class is not readable yet. See [Known limitations](known-limitations.md#member-metadata-is-not-visible-inside-a-class-decorator-body).
- On a private member (`#name`), the decorator throws [`PRIVATE_MEMBER_UNSUPPORTED`](exceptions.md#reflectmetadataerrorcode).
- On a member, when `context.metadata` is `undefined`, the decorator throws [`DECORATOR_METADATA_UNAVAILABLE`](exceptions.md#reflectmetadataerrorcode).
