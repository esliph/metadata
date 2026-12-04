# About metadata lookup

Every call to the library names a place: a class, a member or a parameter, on a given object. This page discusses how those places relate to each other, how inheritance falls out of the prototype chain, and why the library reads that chain again on every call instead of caching results.

## The object is the address

The library keeps the metadata of each object apart, and it uses the object exactly as the caller passes it. A class, its prototype and one of its instances are three objects, so they are three addresses. Nothing redirects a call from an instance to its class, or from a class to its prototype.

That can look strict. A caller who wants the metadata of an instance method must pass `Class.prototype`, not `Class`, and metadata stored on one instance stays invisible from the class. In exchange, every object means one thing, and two behaviors that users rely on come for free: a static member and an instance member with the same name never share metadata, because they live on different objects, and an object literal keeps its own metadata instead of sharing the metadata of `Object`. `reflect-metadata` makes the same choice, and the library follows it so that code moved from one to the other reads the same values. Earlier versions of this library did redirect calls, and each redirection was a difference someone had to discover.

Within one object, members and parameters get their own compartments. The metadata of the object, of its member `'find'` and of parameter `0` of `'find'` never mix, even when they use the same key. A member name is converted the way JavaScript converts a computed property name, so `1` and `'1'` reach the same compartment, while two symbols with the same description stay apart. The full list of combinations is in [Metadata locations](../reference/metadata-locations.md).

The decorators follow a convention on top of this: class metadata and static members on the class, instance members on `Class.prototype`. The storage does not enforce it. It is the convention that legacy decorators created, because they received the prototype for instance members, and keeping it lets readers of `reflect-metadata` metadata look in the same places.

## Inheritance is the prototype chain

The library has no notion of a class hierarchy. Inheritance comes from the prototype chain, which JavaScript already maintains: a read that follows inheritance asks the target, then the next object in its chain, then the next, until one of them holds the key.

For classes declared with `class ... extends`, the chain of a subclass passes through its parent class, and the chain of the subclass prototype passes through the parent prototype. So a subclass sees the class metadata of its parent, and a subclass prototype sees the member metadata of the parent prototype, without the library doing anything special. Code written before `class` existed, where a constructor function inherits only through its `prototype` object, needs one adjustment: the library steps from such a constructor to the constructor of the inherited prototype. The rule comes from `reflect-metadata`, which applies it for the same code.

The read stops at the first object that holds the key, even when the stored value is `undefined`. Presence and value are separate questions. That lets a subclass hide an inherited value by storing `undefined` over it, and it is why `hasOwnMetadata` can be `true` while `getOwnMetadata` returns `undefined`.

## Why there is no cache

A read that follows inheritance costs one lookup per level of the chain, and class chains are short: the inheritance depth, plus `Function.prototype` and `Object.prototype`. Caching the result would save those lookups, and it would also take on a problem that is harder than it looks.

A cached answer for a subclass depends on every object in its chain. A write to a parent invalidates the answers of every descendant, and the cache has no list of descendants. `Object.setPrototypeOf` changes a chain, and the language gives no signal when it happens. An earlier version of this library cached per target and cleared only the target being written, and it returned stale values for subclasses after a write to their parent. Without a cache, every read reflects the current state of every object in the chain, and there is no invalidation to get wrong. `reflect-metadata` makes the same choice.

The cost of this decision has not been measured. It would be worth revisiting if a program shows the lookups on a hot path; [Design decisions](architecture/design-decisions.md#no-lookup-cache) records what a cache would need.

## Weak references

The library holds the metadata of each object in a `WeakMap` keyed by that object. The store therefore never keeps a class or an instance alive: when nothing else references the object, the object and its metadata are collected together. A store can hold metadata for short-lived objects, such as request instances, without a cleanup step.

## Related

- [About decorator metadata](decorator-metadata.md): how decorators get their metadata into this storage.
- [Metadata locations](../reference/metadata-locations.md): the combinations and the lookup order, as reference.
