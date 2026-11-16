Optimistic locking detects that a document changed between the moment you loaded it and the moment you save it,
so that a save does not silently overwrite a change it has not seen.

## The problem

`save()` writes every property of the entity. Take two administrators who edit the same product at the same time:

1. Alice loads the product (stock 10, price 15) and changes the stock to 9.
2. Bob loads the same product (stock 10, price 15) and changes the price to 20.
3. Alice saves: the document is stock 9, price 15.
4. Bob saves: his entity still has stock 10, so the document becomes stock 10, price 20. The change of Alice is lost, and nobody knows.

## The solution: a version

Add a `@Version()` property to the model. Here, the `Product` model of [Models](https://github.com/Pop-Code/nestjs-mongo/wiki/Models):

```ts
import { Collection, Entity, Version } from 'nestjs-mongo';

@Collection('products')
export class Product extends Entity {
    /* the other properties */

    @Version()
    version?: number; // 1 on insert, + 1 on each update
}
```

Each update now checks the version of the entity against the version of the document. With the same story:

1. Alice and Bob load the product at version 1.
2. Alice saves: the document has version 1 like her entity, so it is updated, to version 2.
3. Bob saves: his entity has version 1, the document has version 2. `save()` throws an `OptimisticLockException`, and the document keeps the change of Alice.

`OptimisticLockException` is a NestJS `ConflictException`: thrown from a controller, Bob gets a `409 Conflict`, reloads the product, and sees the new stock.

## Retry automatically

When the change does not depend on what the user saw, reload the entity and apply the change again. In the `ProductService` of
[Finding entities](https://github.com/Pop-Code/nestjs-mongo/wiki/Finding-entities) (`this.products` is the repository of the `Product` model):

```ts
// in ProductService
async setPrice(id: ObjectId, price: number): Promise<Product> {
    for (let attempt = 1; attempt <= 3; attempt++) {
        const product = await this.products.findOneOrFail({ _id: id }); // the last version
        try {
            return await this.products.patch(product, { price });
        } catch (e) {
            if (!(e instanceof OptimisticLockException)) throw e; // another error: stop
            // changed by someone else since the load: try again with the new version
        }
    }
    throw new ConflictException('The product changes too often, try again later');
}
```

## How the version changes

| Operation                                                         | Version                                                     |
| ----------------------------------------------------------------- | ----------------------------------------------------------- |
| insert (`save()`, `insertMany()`)                                 | set to 1                                                    |
| `save()`, `patch()`                                               | checked, then incremented                                   |
| `updateOne()`, `updateMany()`, `findOneAndUpdate()`, `upsert()`   | incremented (not checked), unless the update sets it        |
| `bulkWrite()`, the native collection                              | not changed                                                 |

An entity with an `_id` but no version (created by your code, not loaded) is inserted when the document does not exist, and throws an
`OptimisticLockException` when it exists.

## When not to use it

For a counter like the stock, an [atomic update](https://github.com/Pop-Code/nestjs-mongo/wiki/Atomic-updates) (`$inc`) is simpler:
MongoDB applies each change in turn, so there is no conflict to handle.

Next: [Relationships](https://github.com/Pop-Code/nestjs-mongo/wiki/Relationships)
