# Exceptions

## ReflectMetadataException

```ts
class ReflectMetadataException extends TypeError {
  readonly code: ReflectMetadataErrorCode
}
```

Base class of every error that the library throws. `error instanceof TypeError` is `true`. `code` identifies the error. Every code except `TARGET_METADATA_INVALID` is thrown as an instance of this class.

## InvalidTargetReflectMetadataException

```ts
class InvalidTargetReflectMetadataException extends ReflectMetadataException
```

Thrown when a target is not valid ([Valid targets](metadata-locations.md#valid-targets)).

| Property  | Value                                                                                                                           |
| --------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `code`    | `ReflectMetadataErrorCode.TARGET_METADATA_INVALID`                                                                              |
| `message` | Storage methods: `The target must be a "function (class)" or an "object", but a "<typeof target>" was received.`                |
|           | Class form of `decorate`: `The target of a class decorator must be a "function (class)", but a "<typeof target>" was received.` |

## ReflectMetadataErrorCode

```ts
enum ReflectMetadataErrorCode {
  TARGET_METADATA_INVALID = 'TARGET_METADATA_INVALID',
  DECORATORS_INVALID = 'DECORATORS_INVALID',
  DECORATOR_ATTRIBUTES_INVALID = 'DECORATOR_ATTRIBUTES_INVALID',
  CLASS_DECORATOR_RESULT_INVALID = 'CLASS_DECORATOR_RESULT_INVALID',
  MEMBER_DECORATOR_RESULT_INVALID = 'MEMBER_DECORATOR_RESULT_INVALID',
  DECORATOR_METADATA_UNAVAILABLE = 'DECORATOR_METADATA_UNAVAILABLE',
  PRIVATE_MEMBER_UNSUPPORTED = 'PRIVATE_MEMBER_UNSUPPORTED',
}
```

| Code                              | Class                                   | Thrown when                                                                                                                    |
| --------------------------------- | --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `TARGET_METADATA_INVALID`         | `InvalidTargetReflectMetadataException` | A storage method receives an invalid target, or `decorate` receives one. The class form of `decorate` accepts only a function. |
| `DECORATORS_INVALID`              | `ReflectMetadataException`              | The first argument of `decorate` is not an array.                                                                              |
| `DECORATOR_ATTRIBUTES_INVALID`    | `ReflectMetadataException`              | The `attributes` argument of `decorate` is not an object, `null` or `undefined`.                                               |
| `CLASS_DECORATOR_RESULT_INVALID`  | `ReflectMetadataException`              | A decorator called by the class form of `decorate` returns a value that is not a function, `null` or `undefined`.              |
| `MEMBER_DECORATOR_RESULT_INVALID` | `ReflectMetadataException`              | A decorator called by the member form of `decorate` returns a value that is not an object, `null` or `undefined`.              |
| `DECORATOR_METADATA_UNAVAILABLE`  | `ReflectMetadataException`              | `metadata` or `metadataParam` decorates a member while `context.metadata` is `undefined`.                                      |
| `PRIVATE_MEMBER_UNSUPPORTED`      | `ReflectMetadataException`              | `metadata` or `metadataParam` decorates a private member (`#name`).                                                            |
