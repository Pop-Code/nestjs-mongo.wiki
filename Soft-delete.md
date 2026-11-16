With soft delete, a deleted document is not removed: it stays in the collection with the date of its deletion, and the queries ignore it.
You can still find it on purpose, restore it, or remove it for good later.

Use it when a deletion must be reversible, or when other documents still need the deleted one (an order still shows a deleted product).

## Enable it on a model

Add a `@DeletedAt()` property to the model. Here, the `Product` model of [Models](https://github.com/Pop-Code/nestjs-mongo/wiki/Models):

```ts
import { Collection, DeletedAt, Entity } from 'nestjs-mongo';

@Collection('products')
export class Product extends Entity {
    /* the other properties */

    @DeletedAt()
    deletedAt?: Date; // undefined: not deleted. A date: deleted at this date
}
```

The examples are methods of the `ProductService` of [Finding entities](https://github.com/Pop-Code/nestjs-mongo/wiki/Finding-entities)
(`this.products` is the repository of the `Product` model).

## Delete

The usual [delete methods](https://github.com/Pop-Code/nestjs-mongo/wiki/Deleting-entities) now set `deletedAt` instead of removing the document:

```ts
// in ProductService
async discontinue(id: ObjectId): Promise<void> {
    await this.products.deleteOne({ _id: id }); // sets deletedAt: the document stays
}
```

## Find

The queries ignore the deleted products. Pass `{ withDeleted: true }` to include them, or filter on `deletedAt` to get only them:

```ts
// in ProductService
async findById(id: ObjectId): Promise<Product | undefined> {
    return await this.products.findById(id); // undefined when the product is deleted
}

async findEvenDeleted(id: ObjectId): Promise<Product | undefined> {
    return await this.products.findById(id, { withDeleted: true }); // the product, deleted or not
}

async listDiscontinued(): Promise<Product[]> {
    // a filter on deletedAt is used as it is: only the deleted products
    return await (await this.products.find({ deletedAt: { $exists: true } })).toArray();
}
```

## Restore or remove for good

```ts
// in ProductService
async restore(id: ObjectId): Promise<void> {
    await this.products.restore({ _id: id }); // removes deletedAt: the product is back in the queries
}

async purge(id: ObjectId): Promise<void> {
    await this.products.deleteOne({ _id: id }, { hard: true, withDeleted: true }); // removes the document
}
```

## Which methods ignore the deleted documents

| Ignore them, unless `withDeleted: true`                                                                                                             | Include them                                             |
| --------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| `find`, `findOne`, `findById`, `findByIds`, `findOneOrFail`, `count`, `exists`, `distinct`, `paginate`, `paginateByCursor`, `aggregate`, `findWithRelationships` | `estimatedCount`                                         |
| `updateOne`, `updateMany`, `findOneAndUpdate`, `upsert`                                                                                             | `bulkWrite`, the native collection                       |
| `deleteOne`, `deleteMany`, `findOneAndDelete`                                                                                                       | `@IsUnique`: a deleted product keeps its `sku`           |

## Cascades

When a deleted entity has [cascades](https://github.com/Pop-Code/nestjs-mongo/wiki/Cascade-delete), the related entities of the models with a
`@DeletedAt()` property are soft deleted too, and the others are removed. With `{ hard: true }`, the whole cascade removes the documents.

Next: [Optimistic locking](https://github.com/Pop-Code/nestjs-mongo/wiki/Optimistic-locking)
