# How to read member metadata in a class decorator

This guide shows how a class decorator reads the metadata that member decorators wrote on the same class, for example to register the routes of a controller when the class is defined.

Inside the body of a class decorator, member metadata of the same class is not readable yet ([Known limitations](../reference/known-limitations.md#member-metadata-is-not-visible-inside-a-class-decorator-body)). Read it in an initializer of the class decorator, which runs once the class definition completes.

## Read the metadata in `context.addInitializer`

Register an initializer from the class decorator and read the members inside it. `this` is the decorated class:

```ts
import { Reflect } from '@esliph/metadata'

export const routes = new Map<Function, string[]>()

export function Get(path: string) {
  return Reflect.metadata('http:get', path)
}

export function Controller(prefix: string) {
  return (_value: Function, context: ClassDecoratorContext) => {
    context.addInitializer(function () {
      const prototype = this.prototype
      const paths = Object.getOwnPropertyNames(prototype)
        .map(method => Reflect.getMetadata('http:get', prototype, method) as string | undefined)
        .filter(path => path !== undefined)

      routes.set(this, paths.map(path => prefix + path))
    })
  }
}

@Controller('/users')
class UsersController {
  @Get('/')
  list() {}

  @Get('/:id')
  find() {}
}

routes.get(UsersController) // ['/users/', '/users/:id']
```

The initializer runs before the statement that follows the class, so the routes are registered as soon as the class exists.

## Write class metadata from the initializer

To store the result as metadata of the class, call `defineMetadata` in the initializer:

```ts
export function Controller(prefix: string) {
  return (_value: Function, context: ClassDecoratorContext) => {
    context.addInitializer(function () {
      const prototype = this.prototype
      const paths = Object.getOwnPropertyNames(prototype)
        .map(method => Reflect.getMetadata('http:get', prototype, method) as string | undefined)
        .filter(path => path !== undefined)

      Reflect.defineMetadata('http:routes', paths.map(path => prefix + path), this)
    })
  }
}
```

`Reflect.getMetadata('http:routes', UsersController)` then returns `['/users/', '/users/:id']`.

## Related

- [About decorator metadata](../explanation/decorator-metadata.md#the-class-decorator-body-runs-too-early): why the class decorator body cannot see member metadata.
