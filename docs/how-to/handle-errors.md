# How to handle errors from the library

This guide shows how to recognize the errors that the library throws and react to one kind of error.

## Catch the errors of the library

Every error that the library itself throws is a `ReflectMetadataException`. Errors thrown by your own decorators, through `decorate`, pass through unchanged. Test for the class and rethrow anything else:

```ts
import { Reflect, ReflectMetadataException } from '@esliph/metadata'

function readRole(target: any) {
  try {
    return Reflect.getMetadata('role', target) as string | undefined
  } catch (error) {
    if (error instanceof ReflectMetadataException) {
      return undefined
    }

    throw error
  }
}

readRole('not a class') // undefined
```

`ReflectMetadataException` extends `TypeError`, so code that catches the `TypeError` of `reflect-metadata` keeps working.

## React to one error code

Compare `error.code` with a member of `ReflectMetadataErrorCode`:

```ts
import { Reflect, ReflectMetadataErrorCode, ReflectMetadataException } from '@esliph/metadata'

function isInvalidTarget(error: unknown) {
  return error instanceof ReflectMetadataException && error.code === ReflectMetadataErrorCode.TARGET_METADATA_INVALID
}

try {
  Reflect.defineMetadata('role', 'service', null as any)
} catch (error) {
  isInvalidTarget(error) // true
}
```

Use the code, not the subclass: only `TARGET_METADATA_INVALID` has a subclass of its own, and every other code is thrown as `ReflectMetadataException`.

## Check a target before the call

To avoid the exception, test the target with the same rule the library applies: an object that is not `null`, or a function.

```ts
function isMetadataTarget(value: unknown): value is object {
  return typeof value === 'object' ? value !== null : typeof value === 'function'
}

isMetadataTarget(class {}) // true
isMetadataTarget('text') // false
```

## Related

- [Exceptions](../reference/exceptions.md): every code and when it is thrown.
