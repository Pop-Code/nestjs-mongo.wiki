An atomic update changes documents directly in MongoDB with [update operators](https://www.mongodb.com/docs/manual/reference/operator/update/)
(`$set`, `$inc`, `$push`...), without loading them first.

## Why

To sell a product with `save()`, you load it, decrease its stock in your code, and save it. If two customers buy it at the same time,
both requests load a stock of 1, both write a stock of 0, and the product is sold twice.

An atomic update asks MongoDB to do the change: "if the stock is greater than 0, decrease it by 1". MongoDB runs it in one step,
so only one of the two requests succeeds.

The examples are methods of the `ProductService` of [Finding entities](https://github.com/Pop-Code/nestjs-mongo/wiki/Finding-entities)
(`this.products` is the repository of the `Product` model).

## Update one or many documents

`updateOne()` changes the first document that matches the filter, `updateMany()` all of them. They return how many documents matched and changed:

```ts
// in ProductService
async sellOne(id: ObjectId): Promise<boolean> {
    // decreases the stock only when it is greater than 0
    const result = await this.products.updateOne({ _id: id, stock: { $gt: 0 } }, { $inc: { stock: -1 } });
    return result.modifiedCount === 1; // false: out of stock
}

async tagCheapProducts(): Promise<number> {
    const result = await this.products.updateMany({ price: { $lt: 10 } }, { $addToSet: { tags: 'cheap' } });
    return result.modifiedCount; // the count of changed products
}
```

The update can also be an [aggregation pipeline](https://www.mongodb.com/docs/manual/tutorial/update-documents-with-aggregation-pipeline/),
to compute the new values from the document:

```ts
// in ProductService
async trimNames(): Promise<void> {
    await this.products.updateMany({}, [{ $set: { name: { $trim: { input: '$name' } } } }]);
}
```

## Update and get the entity

`findOneAndUpdate()` updates the first document that matches, and returns it as an entity, after the update. It returns `undefined` when no document
matches:

```ts
// in ProductService
async reserve(id: ObjectId): Promise<Product> {
    const product = await this.products.findOneAndUpdate({ _id: id, stock: { $gt: 0 } }, { $inc: { stock: -1 } });
    if (product === undefined) {
        throw new ConflictException('Out of stock');
    }
    return product; // the product with its new stock
}
```

Pass `{ returnDocument: 'before' }` to get the entity as it was before the update.

## Update or insert

`upsert()` updates the document that matches the filter with the values, and inserts it when no document matches. It returns the entity.
With the `UserService` of [Saving entities](https://github.com/Pop-Code/nestjs-mongo/wiki/Saving-entities):

```ts
// in UserService
async syncFromCrm(email: string, name: string): Promise<User> {
    // the first time: inserts { email, name, createdAt, updatedAt }. The next times: updates the name
    return await this.users.upsert({ email }, { name });
}
```

## Several operations in one request

`bulkWrite()` sends a list of operations to MongoDB in one request:

```ts
// in ProductService
async applyInventory(counts: Array<{ id: ObjectId; stock: number }>): Promise<void> {
    await this.products.bulkWrite(
        counts.map(({ id, stock }) => ({ updateOne: { filter: { _id: id }, update: { $set: { stock } } } }))
    );
}
```

## What they do and do not do

The atomic updates do not load the entities, so:

- the entities are **not validated**, and the [hooks](https://github.com/Pop-Code/nestjs-mongo/wiki/Lifecycle-hooks) do **not** run:
  check the values yourself, or use [`save()` / `patch()`](https://github.com/Pop-Code/nestjs-mongo/wiki/Saving-entities) when you need them,
- a value already used in a unique index throws a `DuplicateKeyException`.

`updateOne()`, `updateMany()`, `findOneAndUpdate()` and `upsert()` also:

- set `updatedAt` (pass `{ timestamps: false }` not to),
- increment the [`@Version()`](https://github.com/Pop-Code/nestjs-mongo/wiki/Optimistic-locking) property, unless the update sets it,
- ignore the [soft deleted](https://github.com/Pop-Code/nestjs-mongo/wiki/Soft-delete) documents, unless you pass `{ withDeleted: true }`.

`bulkWrite()` sends the operations as they are.

Next: [Deleting entities](https://github.com/Pop-Code/nestjs-mongo/wiki/Deleting-entities)
