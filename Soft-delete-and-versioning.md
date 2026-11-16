## Soft delete

Add a `@DeletedAt()` property to keep the deleted documents: the deletes set its date instead of removing the documents,
and the queries ignore them.

```ts
import { Collection, DeletedAt, Entity } from 'nestjs-mongo';

@Collection('projects')
export class Project extends Entity {
    @IsString()
    name: string;

    @DeletedAt()
    deletedAt?: Date;
}
```

```ts
await this.projects.deleteOne({ _id: id }); // sets deletedAt
await this.projects.findById(id); // undefined
await this.projects.findById(id, { withDeleted: true }); // the project, with its deletedAt date
await this.projects.count({ deletedAt: { $exists: true } }); // a filter on the property disables the soft delete condition

await this.projects.restore({ _id: id }); // removes deletedAt
await this.projects.deleteOne({ _id: id }, { hard: true }); // removes the document
```

- `deleteOne()`, `deleteMany()` and `findOneAndDelete()` soft delete, unless `hard: true`. The [cascades](https://github.com/Pop-Code/nestjs-mongo/wiki/Relationships#cascade-delete)
  soft delete the related entities of the models with a `@DeletedAt()` property, and remove the others.
- `find`, `findOne`, `findById`, `count`, `exists`, `distinct`, `paginate`, `aggregate`, `updateOne`, `updateMany`, `findOneAndUpdate` and `findWithRelationships`
  ignore the soft deleted documents. Pass `withDeleted: true` to include them.
- `estimatedCount()` and the native collection include them.
- `@IsUnique` counts the soft deleted documents, like the unique index: a deleted document still holds its unique values.

## Optimistic locking

Add a `@Version()` property to detect concurrent changes: `save()` and `patch()` throw an `OptimisticLockException` (a `409 Conflict`)
when the document was changed since the entity was loaded, instead of overwriting the other change.

```ts
import { Collection, Entity, Version } from 'nestjs-mongo';

@Collection('documents')
export class Document extends Entity {
    @IsString()
    content: string;

    @Version()
    version?: number;
}
```

```ts
const doc = await this.documents.findOneOrFail({ _id: id }); // version 3
doc.content = 'new content';
await this.documents.save(doc); // updates only if the version is still 3, then doc.version is 4
```

- The version is 1 on insert, and incremented by each update: `save()`, `patch()`, and the atomic updates (`updateOne`, `updateMany`, `findOneAndUpdate`, `upsert`)
  unless they set the version themselves.
- An entity with an `_id` and no version is inserted when the document does not exist, and throws an `OptimisticLockException` when it exists.
- Catch the exception to reload the entity and apply the change again, or return the `409` to the client.

Next: [Transactions](https://github.com/Pop-Code/nestjs-mongo/wiki/Transactions)
