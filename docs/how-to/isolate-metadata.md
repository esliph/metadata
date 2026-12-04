# How to isolate metadata in separate stores

This guide shows how to keep metadata out of the global `Reflect` store: for a library that owns its keys, and for tests that must not share state.

Every `new ReflectMetadata()` is a store with the full API, and no other store sees what it holds. Keep the global `Reflect` when one package writes metadata that another package reads.

## Give a library its own store

Create the store in one module and export only the decorators and readers that use it:

```ts
import { ReflectMetadata } from '@esliph/metadata'

const store = new ReflectMetadata()

export function Entity(table: string) {
  return store.metadata('orm:table', table)
}

export function getTable(target: object) {
  return store.getMetadata('orm:table', target) as string | undefined
}
```

A decorator writes to the store that created it, so read with the same store:

```ts
import { Reflect } from '@esliph/metadata'

@Entity('users')
class User {}

getTable(User) // 'users'
Reflect.getMetadata('orm:table', User) // undefined
```

## Start each test with an empty store

Create a store before each test, and declare the decorated classes inside the test, after the store exists:

```ts
import { beforeEach, expect, test } from 'vitest'

import { ReflectMetadata } from '@esliph/metadata'

let store: ReflectMetadata

beforeEach(() => {
  store = new ReflectMetadata()
})

test('reads class metadata', () => {
  @store.metadata('role', 'service')
  class UserService {}

  expect(store.getMetadata('role', UserService)).toBe('service')
})
```

- A store cannot be cleared. A new store is the only way to start empty.
- A class declared at module level is decorated once, with the store that existed at that moment.
- Code under test that imports the global `Reflect` keeps writing to the global store. Declare new classes in each test so that tests do not read each other's metadata.

## Related

- [API](../reference/api.md#reflectmetadata): the methods of a store.
