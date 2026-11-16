With soft delete, a deleted document stays in the collection with a deletion date, and the queries ignore it. You can restore it later.

## Enable it on a model

Add a `@DeletedAt()` property:

```ts
import { Collection, DeletedAt, Entity } from 'nestjs-mongo';

@Collection('products')
export class Product extends Entity {
    @IsString()
    name: string;

    @DeletedAt()
    deletedAt?: Date;
}
```

## Delete, find and restore

```ts
await this.products.deleteOne({ _id: id }); // sets deletedAt, the document stays

await this.products.findById(id); // undefined: the queries ignore it
await this.products.findById(id, { withDeleted: true }); // the product, with its deletedAt date
await this.products.find({ deletedAt: { $exists: true } }); // a filter on deletedAt: only the deleted products

await this.products.restore({ _id: id }); // removes deletedAt
await this.products.deleteOne({ _id: id }, { hard: true }); // removes the document for good
```

## What ignores the deleted documents

| Ignore them (unless `withDeleted: true`)                                                                 | Include them                                  |
| -------------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| `find`, `findOne`, `findById`, `findByIds`, `findOneOrFail`, `count`, `exists`, `distinct`, `paginate`, `paginateByCursor`, `aggregate`, `findWithRelationships` | `estimatedCount`                              |
| `updateOne`, `updateMany`, `findOneAndUpdate`, `upsert`                                                  | `bulkWrite`, the native collection            |
| `deleteOne`, `deleteMany`, `findOneAndDelete`                                                            | `@IsUnique` (a deleted document keeps its unique values) |

A filter on the `@DeletedAt()` property (like `{ deletedAt: { $exists: true } }`) is used as it is.

## Cascades

A [cascade](https://github.com/Pop-Code/nestjs-mongo/wiki/Cascade-delete) soft deletes the related entities of the models that have a `@DeletedAt()`
property, and removes the others. With `hard: true`, the whole cascade removes the documents.

Next: [Optimistic locking](https://github.com/Pop-Code/nestjs-mongo/wiki/Optimistic-locking)
