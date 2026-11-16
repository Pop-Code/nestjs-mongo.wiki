## Summary

v0.17 adds the methods and features of a complete ORM (queries and updates, `patch`, `@Version`, `@DeletedAt`, lifecycle hooks, `@Transactional()`,
relationships loading, migrations, schema validation, health checks, testing helpers) and fixes several bugs of `save()`, `merge()` and the validators.
The requirements are the ones of v0.16. The changes below apply when upgrading from v0.16.

## Changes

- **Validation errors**: the default `exceptionFactory` throws an `EntityValidationException` (a `BadRequestException`, `400`), whose `errors` property holds the
  `ValidationError[]`. It threw the array itself. If you catch the array, read `error.errors`, or set `exceptionFactory: (errors) => errors` to keep the old behavior.
- **`deleteOne()`** resolves `{ deletedCount: 0 }` when no document matches: it threw a `NotFoundException`. Check `deletedCount`, or find the entity with `findOneOrFail()` first.
  `EntityService.delete()` still throws a `NotFoundException`.
- **`deleteMany()`** deletes the documents it found (by `_id`) and runs the cascades and hooks of each of them: a document inserted between the find and the delete is no longer deleted.
- **Indexes**: an index that can not be created throws an error when the models are registered, and the application does not start (it was logged with `console.error`).
  Drop the conflicting index, or use the `syncIndexes: true` option.
- **`merge()`** merges the sub objects (their other properties are kept, they were replaced), sets the `null` values (they were ignored), and still ignores the `undefined` values.
- **Loading the entities** no longer uses class-transformer's `plainToInstance()`: the `ObjectId` and `Date` values of the documents are kept, and the
  class-transformer `@Type()`, `@Transform()`, `@Exclude()` and `@Expose()` decorators are still applied. For the embedded documents, `@Embedded(() => Class)`
  can replace `@Type(() => Class)`. `fromPlain(data, options)` with class-transformer options still uses `plainToInstance()`.
- **`save()`** of an entity with an `_id` set by your code inserts the document when it does not exist (it did nothing).
  The properties without decorators are no longer removed from the entity (they are still not written).
- **`EntityService.update(id, data, true)`** writes only the properties of `data` (with `patch()`), instead of the whole entity.
- **`toJSON()`** removes the `@Exclude()` properties and getters.
- **`MongoModule.forRootAsync()`** returns a `DynamicModule` (no longer a `Promise`): `await MongoModule.forRootAsync(...)` still works.
- **Typing**: the property names of `getRelationship()` / `getRelationships()` must be properties of the entity, and `EntityRepository.save()` / `deleteMany()`
  take typed options (no more `...args`).
- `@IsUnique` counts the soft deleted documents, and `@IsUnique` / `@IsValidRelationship` keep their message per validation (concurrent validations could mix them).

## New

| Feature                                                    | Guide                                                                 |
| ---------------------------------------------------------- | --------------------------------------------------------------------- |
| `findById`, `findOneOrFail`, `exists`, `distinct`...       | [Finding entities](https://github.com/Pop-Code/nestjs-mongo/wiki/Finding-entities)                     |
| `paginate`, `paginateByCursor`                             | [Pagination](https://github.com/Pop-Code/nestjs-mongo/wiki/Pagination)                                 |
| `aggregate` with `as`                                      | [Aggregations](https://github.com/Pop-Code/nestjs-mongo/wiki/Aggregations)                             |
| `patch`, `insertMany`, `saveMany`                          | [Saving entities](https://github.com/Pop-Code/nestjs-mongo/wiki/Saving-entities)                       |
| `updateOne`, `findOneAndUpdate`, `upsert`, `bulkWrite`     | [Atomic updates](https://github.com/Pop-Code/nestjs-mongo/wiki/Atomic-updates)                         |
| `@DeletedAt()`                                             | [Soft delete](https://github.com/Pop-Code/nestjs-mongo/wiki/Soft-delete)                               |
| `@Version()`                                               | [Optimistic locking](https://github.com/Pop-Code/nestjs-mongo/wiki/Optimistic-locking)                 |
| `populate`, `findWithRelationships`                        | [Loading relationships](https://github.com/Pop-Code/nestjs-mongo/wiki/Loading-relationships)           |
| `@BeforeInsert()`, `@AfterLoad()`...                       | [Lifecycle hooks](https://github.com/Pop-Code/nestjs-mongo/wiki/Lifecycle-hooks)                       |
| `@Transactional()`, `withTransaction()`                    | [Transactions](https://github.com/Pop-Code/nestjs-mongo/wiki/Transactions)                             |
| `@Embedded()`, `@Field()`                                  | [Embedded documents and types](https://github.com/Pop-Code/nestjs-mongo/wiki/Embedded-documents-and-types) |
| class `@Index()`, `syncIndexes`                            | [Indexes](https://github.com/Pop-Code/nestjs-mongo/wiki/Indexes)                                       |
| `schemaValidation`                                         | [Validation](https://github.com/Pop-Code/nestjs-mongo/wiki/Validation#schema-validation)               |
| `forRoot()`, `useClass`, `useExisting`                     | [Configuration](https://github.com/Pop-Code/nestjs-mongo/wiki/Configuration)                           |
| the exceptions                                             | [Errors](https://github.com/Pop-Code/nestjs-mongo/wiki/Errors)                                         |
| `MigrationRunner`, `nestjs-mongo migrate`                  | [Migrations](https://github.com/Pop-Code/nestjs-mongo/wiki/Migrations)                                 |
| `MongoHealthIndicator`                                     | [Health checks](https://github.com/Pop-Code/nestjs-mongo/wiki/Health-checks)                           |
| `nestjs-mongo/testing`                                     | [Testing](https://github.com/Pop-Code/nestjs-mongo/wiki/Testing)                                       |

The full list is in the [Changelog](https://github.com/Pop-Code/nestjs-mongo/blob/master/CHANGELOG.md).
