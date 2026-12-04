# Metadata locations

A location holds the metadata of one object, one member of that object or one parameter. `target`, `propertyKey` and `parameterIndex` select it. `target` is used as given: a class, its prototype and an instance are three different objects with separate metadata.

## Location table

| `target`  | `propertyKey` | `parameterIndex` | Location                                      |
| --------- | ------------- | ---------------- | --------------------------------------------- |
| An object | —             | —                | The object                                    |
| An object | member name   | —                | A member of the object                        |
| An object | —             | `n`              | Parameter `n` of the object, as a constructor |
| An object | member name   | `n`              | Parameter `n` of a member of the object       |

Each location has its own keys. The metadata of an object, of its members and of their parameters never mix.

`propertyKey` is converted like a computed property name: a symbol stays a symbol, any other value becomes a string. `1` and `'1'` name the same member. Two symbols with the same description name different members.

## Common calls

| Metadata of                  | Arguments                                      |
| ---------------------------- | ---------------------------------------------- |
| A class                      | `(key, Class)`                                 |
| An instance method or field  | `(key, Class.prototype, 'name')`               |
| A static method or field     | `(key, Class, 'name')`                         |
| A constructor parameter      | `(key, Class, undefined, n)`                   |
| An instance method parameter | `(key, Class.prototype, 'name', n)`            |
| A static method parameter    | `(key, Class, 'name', n)`                      |
| One instance                 | `(key, instance)` or `(key, instance, 'name')` |

## Calls that select different locations

| Call                      | Different from                              |
| ------------------------- | ------------------------------------------- |
| `(key, instance)`         | `(key, Class)` and `(key, Class.prototype)` |
| `(key, Class, 'name')`    | `(key, Class.prototype, 'name')`            |
| `(key, Class, 'name')`    | `(key, Class)`                              |
| `(key, Class, 'name', 0)` | `(key, Class, 'name')`                      |

## Prototype chain

`getMetadata`, `hasMetadata` and `getMetadataKeys` read the location on the target and then the same location on each level of its prototype chain:

| Target    | Levels, in order                                        |
| --------- | ------------------------------------------------------- |
| Class     | `Sub`, `Base`, `Function.prototype`, `Object.prototype` |
| Prototype | `Sub.prototype`, `Base.prototype`, `Object.prototype`   |
| Instance  | the instance, `Class.prototype`, the parent prototypes  |

The next level is `Object.getPrototypeOf(level)`, except for an ES5-style subclass constructor: a function whose prototype is `Function.prototype` while its `prototype` object inherits from another class's `prototype`. Its next level is the `constructor` of that inherited object.

`getOwnMetadata`, `hasOwnMetadata`, `getOwnMetadataKeys`, `defineMetadata` and `deleteMetadata` use only the target.

## Valid targets

| Valid                                                                                                                                                                                                                              | Invalid                                                           |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| Any object that is not `null` and any function: classes, arrow, `async`, generator and bound functions, instances, prototypes, arrays, `Date`, `Map`, frozen objects, object literals, `Object.create(null)`, `Function.prototype` | `null`, `undefined`, booleans, numbers, strings, symbols, bigints |

An invalid target throws [`InvalidTargetReflectMetadataException`](exceptions.md#invalidtargetreflectmetadataexception).
