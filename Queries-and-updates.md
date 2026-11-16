The methods below are on the `EntityManager` (with the model as first argument) and on the repositories (without it).
They use the session of the [session context](https://github.com/Pop-Code/nestjs-mongo/wiki/Transactions), and ignore the
[soft deleted](https://github.com/Pop-Code/nestjs-mongo/wiki/Soft-delete-and-versioning#soft-delete) documents unless `withDeleted: true`.
Filters and updates are typed with the model.

## Finding

```ts
const customer = await this.customers.findById(id); // ObjectId or hex string, Customer | undefined
const customers = await this.customers.findByIds([id1, id2]); // Customer[]
const ada = await this.customers.findOneOrFail({ name: 'Ada' }); // throws a 404 EntityNotFoundException
const found = await this.customers.findOne({ name: 'Ada' }, { projection: { name: 1 } });

const exists = await this.customers.exists({ name: 'Ada' }); // boolean
const count = await this.customers.count({ points: { $gt: 10 } });
const total = await this.customers.estimatedCount(); // from the collection metadata (fast, includes soft deleted documents)
const cities = await this.customers.distinct('address.city', { points: { $gt: 10 } });
```

`find()` returns the native `FindCursor`, mapped to model instances. Iterate it to process large results without loading them all:

```ts
for await (const customer of await this.customers.find({ points: { $gt: 10 } })) {
    /* a Customer instance */
}
```

## Pagination

```ts
// skip / limit (limit is 50 by default), with the count of the documents that match the filter
const { count, data } = await this.customers.paginate({ points: { $gt: 0 } }, { skip: 20, limit: 10, sort: { name: 1 } });

// by _id, faster than skip on large collections
const first = await this.customers.paginateByCursor({}, { limit: 20 });
const second = await this.customers.paginateByCursor({}, { limit: 20, after: first.next }); // next is undefined on the last page
const latest = await this.customers.paginateByCursor({}, { limit: 20, direction: -1 }); // newest first
```

## Updates

```ts
await this.customers.updateOne({ _id: id }, { $inc: { points: 10 }, $push: { tags: 'vip' } });
await this.customers.updateMany({ points: 0 }, { $set: { tags: [] } });
await this.customers.updateMany({}, [{ $set: { name: { $trim: { input: '$name' } } } }]); // pipeline update

// the document after the update (or before, with returnDocument: 'before'), or undefined
const updated = await this.customers.findOneAndUpdate({ _id: id }, { $inc: { points: 1 } });

// update the document that matches the filter, or insert it
const customer = await this.customers.upsert({ email: 'ada@example.com' }, { name: 'Ada' });
```

- The updates set `updatedAt` (pass `timestamps: false` not to) and increment the [`@Version()`](https://github.com/Pop-Code/nestjs-mongo/wiki/Soft-delete-and-versioning#optimistic-locking) property.
- They are atomic, but the entities are not validated and the [hooks](https://github.com/Pop-Code/nestjs-mongo/wiki/Lifecycle-hooks) do not run:
  use `save()` / `patch()` when you need them.
- A write on a unique index throws a `DuplicateKeyException`.

## Bulk writes

```ts
await this.customers.bulkWrite([
    { updateOne: { filter: { _id: id1 }, update: { $inc: { points: 1 } } } },
    { deleteOne: { filter: { _id: id2 } } }
]);
```

## Aggregations

`aggregate()` runs a pipeline on the collection of the model and returns the native `AggregationCursor`.
With `as`, each result is loaded as an instance of a class:

```ts
const groups = await this.customers
    .aggregate<{ _id: string; total: number }>([{ $group: { _id: '$address.city', total: { $sum: '$points' } } }])
    .toArray();

const top = await this.customers.aggregate([{ $sort: { points: -1 } }, { $limit: 3 }], { as: Customer }).toArray(); // Customer[]
```

## The native collection

For anything else, use the collection of the driver. Load the results with `hydrate()` (from a document) or `fromPlain()` when you need model instances:

```ts
const collection = this.em.getCollection(Customer); // mongodb Collection
const docs = await collection.find({ points: { $gt: 10 } }).toArray();
const customers = docs.map((doc) => this.em.hydrate(Customer, doc)); // runs the @AfterLoad() hooks
```

Native collection calls skip validation, hooks, cascades, soft delete and the session of the context: pass `{ session }` yourself if needed.

Next: [Relationships](https://github.com/Pop-Code/nestjs-mongo/wiki/Relationships)
