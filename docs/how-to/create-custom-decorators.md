# How to create custom decorators

This guide shows how to build named decorators on top of `metadata` and `metadataParam`: hide the key, pair each decorator with a reader, limit where a decorator applies and collect values from several decorators.

## Wrap the key in a decorator factory

Return the decorator that `metadata` creates, and keep the key inside the module:

```ts
import { Reflect } from '@esliph/metadata'

const ROUTE_KEY = 'http:route'

export function Route(path: string) {
  return Reflect.metadata(ROUTE_KEY, path)
}
```

For a parameter, wrap `metadataParam` the same way:

```ts
import { Reflect } from '@esliph/metadata'

export function Inject(index: number, token: string) {
  return Reflect.metadataParam(index, 'di:inject', token)
}
```

Every decorator that writes to the same store shares its keys. Prefix string keys with a namespace, such as `http:` or `di:`, or use a `Symbol` as the key: two symbols are always different keys, even with the same description.

## Pair each decorator with a reader

Export a reader next to the decorator, so callers never handle the key:

```ts
export function getRoute(target: object, method: string | symbol) {
  return Reflect.getMetadata(ROUTE_KEY, target, method) as string | undefined
}
```

Pass the prototype for an instance method and the class for a static method:

```ts
class ReportsController {
  @Route('/reports')
  list() {}

  @Route('/reports/new')
  static create() {}
}

getRoute(ReportsController.prototype, 'list') // '/reports'
getRoute(ReportsController, 'create') // '/reports/new'
```

## Limit a decorator to methods

`metadata` accepts every kind of class element. To accept only methods, type the decorator that the factory returns:

```ts
export function Route(path: string) {
  const decorator = Reflect.metadata(ROUTE_KEY, path)

  return (method: Function, context: ClassMethodDecoratorContext) => decorator(method, context)
}
```

TypeScript now rejects `@Route('/x')` on a field, an accessor or a class.

## Collect values from several decorators

`metadata` replaces the value stored under its key. To collect values, read the current list and write a longer one. In a class decorator, write with `defineMetadata`:

```ts
const ROLES_KEY = 'auth:roles'

export function Roles(...roles: string[]) {
  return (target: Function, _context: ClassDecoratorContext) => {
    const current = (Reflect.getOwnMetadata(ROLES_KEY, target) as string[] | undefined) ?? []

    Reflect.defineMetadata(ROLES_KEY, [...current, ...roles], target)
  }
}

@Roles('admin')
@Roles('auditor')
class AuditController {}

Reflect.getMetadata(ROLES_KEY, AuditController) // ['auditor', 'admin']
```

- Read with `getOwnMetadata`. `getMetadata` returns the list of a parent class, and the subclass would copy it into its own list.
- Decorators run from the bottom up, so the lowest one adds its values first.

To collect values on members, write a class decorator that reads them after the class is defined: see [Read member metadata in a class decorator](read-member-metadata-in-a-class-decorator.md).

## Related

- [Isolate metadata in separate stores](isolate-metadata.md): give the decorators of a library their own store.
- [Decorators](../reference/decorators.md): where `metadata` and `metadataParam` store their values.
