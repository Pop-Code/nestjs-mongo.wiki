Optimistic locking detects that a document changed between the moment you loaded it and the moment you save it,
so a save does not overwrite a change it has not seen.

## The problem

```ts
// two requests load the same product at the same time
const a = await this.products.findOneOrFail({ _id: id }); // stock 10
const b = await this.products.findOneOrFail({ _id: id }); // stock 10

a.stock = 9;
await this.products.save(a); // stock 9

b.price = 20;
await this.products.save(b); // writes stock 10 again: the change of a is lost
```

## Enable it on a model

Add a `@Version()` property:

```ts
import { Collection, Entity, Version } from 'nestjs-mongo';

@Collection('products')
export class Product extends Entity {
    /* ... */

    @Version()
    version?: number;
}
```

Now the second `save()` throws an `OptimisticLockException` (`409 Conflict`), and the document keeps the change of the first one:

```ts
await this.products.save(a); // version 1 → 2
await this.products.save(b); // b has version 1, the document has version 2: OptimisticLockException
```

## Handle the conflict

Reload the entity and apply the change again, or return the `409` to the client so it reloads:

```ts
async setPrice(id: ObjectId, price: number) {
    for (let attempt = 0; attempt < 3; attempt++) {
        const product = await this.products.findOneOrFail({ _id: id });
        try {
            return await this.products.patch(product, { price });
        } catch (e) {
            if (!(e instanceof OptimisticLockException)) throw e;
        }
    }
    throw new ConflictException('The product is changed too often, try again');
}
```

## How the version changes

| Operation                                                         | Version                                                     |
| ----------------------------------------------------------------- | ----------------------------------------------------------- |
| insert (`save()`, `insertMany()`)                                 | set to 1                                                    |
| `save()`, `patch()`                                               | checked, then incremented                                   |
| `updateOne()`, `updateMany()`, `findOneAndUpdate()`, `upsert()`   | incremented (not checked), unless the update sets it        |
| `bulkWrite()`, the native collection                              | not changed                                                 |

An entity with an `_id` and no version (created by your code) is inserted when the document does not exist, and throws an `OptimisticLockException` when it exists.

For a counter like `stock`, an [atomic update](https://github.com/Pop-Code/nestjs-mongo/wiki/Atomic-updates) (`$inc`) is simpler: it never conflicts.

Next: [Relationships](https://github.com/Pop-Code/nestjs-mongo/wiki/Relationships)
