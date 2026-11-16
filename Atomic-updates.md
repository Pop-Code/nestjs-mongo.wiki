An atomic update changes the documents in the database with [update operators](https://www.mongodb.com/docs/manual/reference/operator/update/)
(`$set`, `$inc`, `$push`...), without loading them. MongoDB applies it in one step, so concurrent updates do not overwrite each other.

## Update documents

```ts
// decrease the stock of a product, without reading it first
await this.products.updateOne({ _id: id, stock: { $gt: 0 } }, { $inc: { stock: -1 } });

// tag all the products under 10
const result = await this.products.updateMany({ price: { $lt: 10 } }, { $addToSet: { tags: 'cheap' } });
result.modifiedCount;

// with an aggregation pipeline
await this.products.updateMany({}, [{ $set: { name: { $trim: { input: '$name' } } } }]);
```

## Update and get the entity

`findOneAndUpdate()` returns the entity after the update, or `undefined` when no document matches:

```ts
const product = await this.products.findOneAndUpdate({ _id: id, stock: { $gt: 0 } }, { $inc: { stock: -1 } });
if (product === undefined) {
    throw new ConflictException('Out of stock');
}

// the entity before the update
const before = await this.products.findOneAndUpdate({ _id: id }, { $set: { price: 10 } }, { returnDocument: 'before' });
```

## Update or insert

`upsert()` updates the document that matches the filter with the values, or inserts a document with the filter and the values:

```ts
const user = await this.users.upsert({ email: 'ada@example.com' }, { name: 'Ada' });
// the first time: inserts { email: 'ada@example.com', name: 'Ada', createdAt, updatedAt }, then: updates name
```

## Several operations at once

```ts
await this.products.bulkWrite([
    { updateOne: { filter: { _id: tshirtId }, update: { $inc: { stock: -1 } } } },
    { updateOne: { filter: { _id: capId }, update: { $inc: { stock: -2 } } } },
    { deleteOne: { filter: { stock: 0, tags: 'discontinued' } } }
]);
```

## Good to know

- `updateOne()`, `updateMany()`, `findOneAndUpdate()` and `upsert()`:
    - set `updatedAt` (pass `{ timestamps: false }` not to),
    - increment the [`@Version()`](https://github.com/Pop-Code/nestjs-mongo/wiki/Optimistic-locking) property, unless the update sets it,
    - ignore the [soft deleted](https://github.com/Pop-Code/nestjs-mongo/wiki/Soft-delete) documents, unless `withDeleted: true`.
- `bulkWrite()` sends the operations as they are.
- The entities are **not validated** and the [hooks](https://github.com/Pop-Code/nestjs-mongo/wiki/Lifecycle-hooks) do **not** run:
  check the values yourself, or use [`save()` / `patch()`](https://github.com/Pop-Code/nestjs-mongo/wiki/Saving-entities).
- A value already used in a unique index throws a `DuplicateKeyException`.

Next: [Deleting entities](https://github.com/Pop-Code/nestjs-mongo/wiki/Deleting-entities)
