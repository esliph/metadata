# Storage model

For contributors. Data structures, operations and invariants of `MetadataContainer` (`src/core/container.ts`). The reasons behind them are in [Design decisions](../../explanation/architecture/design-decisions.md). The costs below come from reading the code; the repository has no benchmark.

## Data structures

```ts
storage: WeakMap<object, TargetMetadata>

class TargetMetadata {
  members: Map<string | symbol | undefined, MetadataSlot>
  parameters: Map<string | symbol | undefined, Map<number, MetadataSlot>>
}

class MetadataSlot {
  values: Map<MetadataKey, MetadataValue>
  stamps: Map<MetadataKey, number>
}
```

| Field        | Key                                                                | Holds                                                                           |
| ------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------------------- |
| `storage`    | the target, as passed by the caller                                | the `TargetMetadata` of the target; weak, does not keep it alive                |
| `members`    | member name; `undefined` for the target                            | one slot per member                                                             |
| `parameters` | member name; `undefined` for the constructor, then parameter index | one slot per parameter                                                          |
| `values`     | metadata key, compared with `Map` semantics                        | the stored values                                                               |
| `stamps`     | metadata key                                                       | sequence number of the last explicit write, kept only while records are pending |

`deleteMetadata` removes a slot left with no values and no stamps, and then a `TargetMetadata` left with no slots.

Container fields:

| Field            | Holds                                                                  |
| ---------------- | ---------------------------------------------------------------------- |
| `recordsKey`     | a symbol created per container, the property name of its record arrays |
| `nextStamp`      | the last sequence number given to a record or an explicit write        |
| `pendingRecords` | the number of records not yet drained                                  |

## Operations

Every operation validates the target (`assertValidTarget`) and then converts a defined `propertyKey` with `toPropertyKey`, in that order.

| Operation                          | Algorithm                                                                                                                                  | Work per call                                      |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------- |
| `defineMetadata`                   | Drain the target, get or create the slot, `values.set`, mark the write.                                                                    | 1–2 `WeakMap` operations, 1–2 `Map` operations     |
| `getOwnMetadata`, `hasOwnMetadata` | Drain the target, read its slot.                                                                                                           | 1 `WeakMap.get`, 1–2 `Map` operations              |
| `getOwnMetadataKeys`               | Drain the target, copy the keys of its slot.                                                                                               | as above, plus one step per key                    |
| `getMetadata`, `hasMetadata`       | Walk `ordinaryGetPrototypeOf` from the target. At each level, drain it and test the slot with `values.has`. Stop at the first match.       | 1 `WeakMap.get` and 1–2 `Map` operations per level |
| `getMetadataKeys`                  | Walk the whole chain. Append each key not seen before.                                                                                     | the walk, plus a `Set` check per key               |
| `deleteMetadata`                   | Drain the target, `values.delete`, mark the write, remove the empty slot and the empty `TargetMetadata`. Return whether a key was removed. | as `defineMetadata`                                |

A class chain ends at `Function.prototype` and `Object.prototype`, so a walk visits the inheritance depth plus two levels. No result is cached.

## Decorator records and the drain

A member decorator calls `enqueueDecoratorRecord(context.metadata, record)`. The container appends the record, with the next sequence number, to the array stored under `recordsKey` as an own, non-enumerable property of `context.metadata`, and increments `pendingRecords`.

A record holds:

| Field            | Value                                  |
| ---------------- | -------------------------------------- |
| `placement`      | `'static'` or `'instance'`             |
| `propertyKey`    | the member name, after `toPropertyKey` |
| `key`, `value`   | the metadata key and value             |
| `parameterIndex` | the parameter position, or `undefined` |
| `stamp`          | the sequence number                    |

`drain(object)` runs at the start of every operation on the target and at every level of a chain walk:

1. Return when `pendingRecords` is `0`.
2. Find the owner class with `ownerOf(object)`: for a function, the `constructor` of its `prototype` when that constructor's `prototype` is the same object, otherwise the function itself; for any other object, its own `constructor` data property when that is a function whose `prototype` is the object. Properties are read through descriptors, so no getter runs and `object.hasOwnProperty` is never called.
3. Read the own `Symbol.metadata` property of the owner. Return when it is not an object or has no own `recordsKey` property.
4. Delete the array from the metadata object, subtract its length from `pendingRecords` and replay the records in order: a static record to the owner, an instance record to `owner.prototype`.

### Stamps

| Event                                                          | Effect on `stamps`                                                              |
| -------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `defineMetadata` or `deleteMetadata` with `pendingRecords > 0` | sets the key's stamp to the next sequence number                                |
| `defineMetadata` or `deleteMetadata` with `pendingRecords = 0` | deletes the key's stamp                                                         |
| Replay of a record                                             | skipped when the key's stamp is higher than the record's; never removes a stamp |

## Invariants

- A key of `storage` is the object the caller passed, or the owner or `owner.prototype` during a replay.
- A value of `undefined` is stored like any other value, and `has*` reports it as present.
- `pendingRecords` equals the number of records in own `recordsKey` arrays of `Symbol.metadata` objects.
- The container writes only to its own `WeakMap` and to the `recordsKey` property of `context.metadata` objects.
