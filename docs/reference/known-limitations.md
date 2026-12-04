# Known limitations

Behaviors that differ from what most users expect. Each section gives the behavior, an example and a workaround. The examples use `import { Reflect } from '@esliph/metadata'`.

## Member metadata is not visible inside a class decorator body

Inside the body of a class decorator, reads of the member metadata of the same class return what they would return without the member decorators, and `deleteMetadata` of that metadata returns `false`. A `defineMetadata` or `deleteMetadata` call made there still takes precedence over the member decorator's value once the class is defined.

```ts
const seen: unknown[] = []

function inspect(value: any, context: ClassDecoratorContext) {
  seen.push(Reflect.getMetadata('column', value.prototype, 'name'))

  context.addInitializer(function (this: any) {
    seen.push(Reflect.getMetadata('column', this.prototype, 'name'))
  })
}

@inspect
class User {
  @Reflect.metadata('column', 'user_name')
  name = ''
}

seen // [undefined, 'user_name']
```

**Workaround:** read inside `context.addInitializer`, as in [Read member metadata in a class decorator](../how-to/read-member-metadata-in-a-class-decorator.md).

**Cause:** [The class decorator body runs too early](../explanation/decorator-metadata.md#the-class-decorator-body-runs-too-early).

## A class decorator that returns an unrelated class drops class metadata written to the original

Class metadata written to the original class stays on the original. Member metadata follows the class that the class decorator returns. A returned subclass of the original reads the class metadata through its prototype chain. An unrelated class, a wrapper function or a `Proxy` does not.

```ts
const replace = (_value: any, _context: ClassDecoratorContext): any => class Unrelated {}

@replace
@Reflect.metadata('role', 'service')
class Original {}

Reflect.getMetadata('role', Original) // undefined
```

The name `Original` refers to `Unrelated`, which has no metadata. `reflect-metadata` returns the same result.

**Workaround:** put the `metadata` decorator above the decorator that replaces the class, so it writes to the replacement. Or return a subclass: `class extends value {}`.

## A decorated class created inside a class decorator loses its member metadata

When a class decorator returns a new class that has member decorators of its own, the member metadata of the new class cannot be read.

```ts
let created: any

const wrap = (value: any, _context: ClassDecoratorContext): any =>
  (created = class extends value {
    @Reflect.metadata('flag', true)
    member() {}
  })

@wrap
class Original {}

Reflect.getMetadata('flag', created.prototype, 'member') // undefined
```

**Workaround:** define the decorated class outside the class decorator, or write its metadata with `defineMetadata` inside the class decorator.

**Cause:** the compiler replaces the `Symbol.metadata` of the returned class with the one of the original class, and the records of the returned class are lost with it. See [About decorator metadata](../explanation/decorator-metadata.md#member-decorators-leave-records-on-the-class).
