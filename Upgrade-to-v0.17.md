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

See the guides: [Queries and updates](https://github.com/Pop-Code/nestjs-mongo/wiki/Queries-and-updates), [Lifecycle hooks](https://github.com/Pop-Code/nestjs-mongo/wiki/Lifecycle-hooks),
[Soft delete and versioning](https://github.com/Pop-Code/nestjs-mongo/wiki/Soft-delete-and-versioning), [`@Transactional()`](https://github.com/Pop-Code/nestjs-mongo/wiki/Transactions#transactional),
[relationships loading](https://github.com/Pop-Code/nestjs-mongo/wiki/Relationships#for-a-list-of-entities), [schema validation](https://github.com/Pop-Code/nestjs-mongo/wiki/Validation-and-indexes#schema-validation),
[Migrations](https://github.com/Pop-Code/nestjs-mongo/wiki/Migrations), [Health checks](https://github.com/Pop-Code/nestjs-mongo/wiki/Health-checks) and [Testing](https://github.com/Pop-Code/nestjs-mongo/wiki/Testing).
The full list is in the [Changelog](https://github.com/Pop-Code/nestjs-mongo/blob/master/CHANGELOG.md).
