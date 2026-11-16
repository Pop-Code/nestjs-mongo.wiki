`aggregate()` runs an [aggregation pipeline](https://www.mongodb.com/docs/manual/core/aggregation-pipeline/) on the collection of a model,
and returns the native `AggregationCursor` of the driver.

## Plain results

Type the results with the generic parameter:

```ts
const sales = await this.orders
    .aggregate<{ _id: string; total: number }>([
        { $match: { status: 'paid' } },
        { $group: { _id: '$userId', total: { $sum: '$total' } } },
        { $sort: { total: -1 } }
    ])
    .toArray();
// [{ _id: ..., total: 1250 }, ...]
```

## Entities

With `as`, each result is loaded as an instance of a class, and its [`@AfterLoad()` hooks](https://github.com/Pop-Code/nestjs-mongo/wiki/Lifecycle-hooks) run:

```ts
const mostExpensive = await this.products
    .aggregate([{ $match: { stock: { $gt: 0 } } }, { $sort: { price: -1 } }, { $limit: 3 }], { as: Product })
    .toArray(); // Product[]
```

## Good to know

- The pipeline runs in the session of the [transaction](https://github.com/Pop-Code/nestjs-mongo/wiki/Transactions) of the context.
- For a model with a [`@DeletedAt()`](https://github.com/Pop-Code/nestjs-mongo/wiki/Soft-delete) property, a `$match` that ignores the soft deleted
  documents is added at the start of the pipeline, unless `withDeleted: true`.
- To load relationships with `$lookup`, see [`findWithRelationships()`](https://github.com/Pop-Code/nestjs-mongo/wiki/Loading-relationships#in-the-same-query).
- The other options are the ones of the driver (`allowDiskUse`, `maxTimeMS`, `hint`...).

Next: [Saving entities](https://github.com/Pop-Code/nestjs-mongo/wiki/Saving-entities)
