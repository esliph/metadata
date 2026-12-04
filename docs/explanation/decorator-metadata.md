# About decorator metadata

The decorators of this library are standard decorators, the model that TypeScript 5 implements from the TC39 proposal. That model hands a member decorator much less than the legacy decorators did, and most of what is unusual about the library's decorators follows from it. This page discusses what changed, how the library gets member metadata onto the class anyway, and the one moment when that metadata is not there yet.

## What a standard decorator receives

A standard decorator is a function called with two arguments: the decorated value and a context object.

A class decorator receives the class itself, so `metadata` on a class writes right away. A member decorator receives the member (the method, the getter or setter, the `{ get, set }` pair of an `accessor`, or `undefined` for a field) and a context that says its name, whether it is static and whether it is private. It does not receive the class or the prototype.

Legacy decorators (`experimentalDecorators`) passed the prototype, or the class for a static member, as the first argument, so a member decorator could store metadata on it immediately. `reflect-metadata` was designed around that, and so was most code that reads decorator metadata.

## Member decorators leave records on the class

The context offers two ways to reach the class from a member decorator.

`context.addInitializer` registers a function that runs later with the class or the instance as `this`. For an instance member, it runs on every construction. An earlier version of the library wrote member metadata there, and it had three consequences: the metadata existed only after the first `new`, a value removed with `deleteMetadata` came back with the next instance, and every construction paid for writes.

`context.metadata`, added in TypeScript 5.2, is one plain object per class, shared by all its decorators. After the class definition, the compiler attaches it to the class as `Class[Symbol.metadata]`. It inherits from the metadata object of the parent class.

The library uses `context.metadata`. Each member decorator appends a record to an array on that object: static or instance, the member name, the key, the value and the parameter position. The array lives under a symbol private to the store, so two stores never see each other's records. It is an own property of the object, because reading through the inherited object would append to the records of the parent class.

The records are not metadata yet. They become metadata when the store first touches the class.

## The store drains the records on first contact

The decorator cannot write the metadata itself: when it runs, the class does not exist. So the store waits. Every operation looks at the object it receives, and every step of a prototype-chain walk looks at the object it reaches. If that object is a class, or the prototype of a class, whose metadata object still holds records, the store takes the records out and replays them in order: static records on the class, instance records on its prototype. Then it runs the operation.

This is why the metadata exists as soon as the class is defined, without any instance. It is also why `getMetadata(key, new Subject(), 'm')` works as the very first call: the walk passes through `Subject.prototype` and drains it before reading.

Replaying in decorator order also reproduces the overwrite rule of `reflect-metadata` under legacy decorators: with two decorators for one key on one member, the top one runs last, so its value stays.

## An explicit write wins over a later replay

Waiting creates a question. A `defineMetadata` or `deleteMetadata` call made after the decorators ran must not be undone when the store replays the older records. The store answers it with sequence numbers: every record and every explicit write gets the next number, and a record does not overwrite a write with a higher number.

The numbers are needed only while some records are pending, and in practice only in one place. The decorators of a class run during its definition, before any user code can touch the class, except a class decorator. Its body runs after the member decorators and before the class is drained. Outside that window, no older record can be pending for a slot that someone writes, so the store drops the numbers again.

## The class decorator body runs too early

The compiler attaches `Symbol.metadata` to the class after all class decorators have run. Inside a class decorator body, the class has no metadata object yet, so the store cannot find the records: a read returns what it would return without the member decorators, and deleting a pending key returns `false`. An explicit write or delete made there still wins later, through the sequence numbers.

The way out is `context.addInitializer` on the class decorator. Class initializers run once the definition completes, when `Symbol.metadata` is attached, so a read there sees the member metadata. [Read member metadata in a class decorator](../how-to/read-member-metadata-in-a-class-decorator.md) shows the pattern.

A context-aware read, one that receives `context.metadata` and drains it directly, would close this gap. [Design decisions](architecture/design-decisions.md#record-member-metadata-through-contextmetadata) names that API as the condition for revisiting the design.

## Symbol.metadata may be missing

Not every runtime defines `Symbol.metadata`. When it is missing, the code that `tsc` emits leaves `context.metadata` undefined, and the decorators have nowhere to put their records. The library defines the symbol when it loads, with `Symbol.for('Symbol.metadata')`, and changes nothing when the runtime already has one. That registered symbol is also the one esbuild uses as its fallback, so classes compiled by esbuild and by `tsc` meet on the same symbol.

This is the library's only global side effect. The alternative was to ask every project to define the symbol, one more setup line in every project that uses the decorators.

## Parameters have no decorator

The TC39 proposal has no parameter decorators: `@Inject() logger: Logger` in a parameter list is a syntax error with standard decorators. `metadataParam(index, key, value)` takes their place. It decorates the method, or the class for a constructor parameter, and names the parameter by its position.

Standard decorators also drop `emitDecoratorMetadata`, so no `design:paramtypes` describes constructor parameters. A dependency injector built on this library reads what the classes declare instead: see [Inject constructor dependencies](../how-to/inject-constructor-dependencies.md).

## Private members are refused

A private member's context names it `'#x'`, a string. Stored under that name, its metadata would collide with a public member that someone named `'#x'` through a computed key. The decorators refuse private members rather than store metadata that a reader could confuse with another member's.

## Related

- [Decorators](../reference/decorators.md): what each decorator stores and where.
- [Design decisions](architecture/design-decisions.md#record-member-metadata-through-contextmetadata): the decision record, with its costs.
- [Storage model](../reference/internals/storage-model.md#decorator-records-and-the-drain): the drain step by step, for contributors.
