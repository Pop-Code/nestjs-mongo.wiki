The errors of the module are NestJS HTTP exceptions: thrown from a controller, they become the right response without an exception filter.

| Exception                   | Status | Thrown by                                                                                 | Properties              |
| --------------------------- | ------ | ----------------------------------------------------------------------------------------- | ----------------------- |
| `EntityValidationException` | 400    | `save()`, `patch()`, `insertMany()` of an invalid entity (the default `exceptionFactory`) | `errors`: the `ValidationError[]` |
| `EntityNotFoundException`   | 404    | `findOneOrFail()`, `patch()` of a document that does not exist                            | `entityName`, `filter`  |
| `DuplicateKeyException`     | 409    | a write of a value already used in a unique index                                         | `keyValue`: the duplicate key |
| `OptimisticLockException`   | 409    | `save()`, `patch()` of a [`@Version()`](https://github.com/Pop-Code/nestjs-mongo/wiki/Optimistic-locking) entity changed since it was loaded | `entityName`, `id`, `version` |

`EntityService.get()` / `delete()` and `RequiredRelationshipPipe` throw a NestJS `NotFoundException`.

## Catch them

Most of the time, let the errors go: thrown from a controller, they become the right response. Catch one when you want another answer.

The [atomic updates](https://github.com/Pop-Code/nestjs-mongo/wiki/Atomic-updates) are not validated, so a `sku` already used is only detected by the unique
index of `@IsUnique()`, with a `DuplicateKeyException`. In the `ProductService` of [Finding entities](https://github.com/Pop-Code/nestjs-mongo/wiki/Finding-entities)
(`this.products` is the repository of the `Product` model), this method answers a `400` with a clear message instead of the `409`:

```ts
import { DuplicateKeyException } from 'nestjs-mongo';

// in ProductService
async changeSku(id: ObjectId, sku: string): Promise<void> {
    try {
        await this.products.updateOne({ _id: id }, { $set: { sku } });
    } catch (e) {
        if (e instanceof DuplicateKeyException) {
            throw new BadRequestException(`The sku ${sku} is already used`); // a 400 instead of the 409
        }
        throw e;
    }
}
```

## Change the validation error

The validation error is built by the `exceptionFactory` option, see [Validation](https://github.com/Pop-Code/nestjs-mongo/wiki/Validation#change-the-error).

Next: [Migrations](https://github.com/Pop-Code/nestjs-mongo/wiki/Migrations)
