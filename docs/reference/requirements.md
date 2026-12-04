# Requirements

| Item                     | Requirement                                           |
| ------------------------ | ----------------------------------------------------- |
| TypeScript               | 5.2 or later                                          |
| `experimentalDecorators` | `false` or absent, for `metadata` and `metadataParam` |
| Node.js                  | 22 or later (`engines` in `package.json`)             |
| Runtime dependencies     | None                                                  |

The storage methods and `decorate` do not use decorator syntax and work with any `experimentalDecorators` setting.

## Package format

| Item              | Value                                                                                                    |
| ----------------- | -------------------------------------------------------------------------------------------------------- |
| Module format     | CommonJS                                                                                                 |
| JavaScript target | ES2019                                                                                                   |
| Type declarations | `dist/index.d.ts`                                                                                        |
| Entry points      | `require('@esliph/metadata')` and `import ... from '@esliph/metadata'`, both resolved to `dist/index.js` |

## Decorator metadata

The decorators read `context.metadata`, which the compiler provides from TypeScript 5.2 on, when `Symbol.metadata` exists at the moment the class is defined. The package defines `Symbol.metadata` when it loads, before any class that uses its decorators. A member decorator that receives `context.metadata` as `undefined`, as with code compiled by TypeScript 5.1 or earlier, throws [`DECORATOR_METADATA_UNAVAILABLE`](exceptions.md#reflectmetadataerrorcode).

## Global side effects

| Global            | Effect of importing the package                                  |
| ----------------- | ---------------------------------------------------------------- |
| `Symbol.metadata` | Set to `Symbol.for('Symbol.metadata')` when the runtime lacks it |
| `Reflect`         | Not changed                                                      |
