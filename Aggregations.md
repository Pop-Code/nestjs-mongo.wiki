An [aggregation pipeline](https://www.mongodb.com/docs/manual/core/aggregation-pipeline/) computes results in MongoDB: totals, groups, statistics...
`aggregate()` runs a pipeline on the collection of a model, and returns the cursor of the driver.

The examples are methods of an `OrderService` and of the `ProductService` of [Finding entities](https://github.com/Pop-Code/nestjs-mongo/wiki/Finding-entities),
for the models of [Models](https://github.com/Pop-Code/nestjs-mongo/wiki/Models):

```ts
@Injectable()
export class OrderService {
    // the repository of the Order model
    constructor(@InjectRepository(Order) private readonly orders: EntityRepository<Order>) {}
}
```

## Compute values

The total spent by each user, from the paid orders. The result is not an `Order`: describe its type with the generic parameter:

```ts
// in OrderService
async totalByUser(): Promise<Array<{ _id: ObjectId; total: number }>> {
    const cursor = this.orders.aggregate<{ _id: ObjectId; total: number }>([
        { $match: { status: 'paid' } }, // the paid orders
        { $group: { _id: '$userId', total: { $sum: '$total' } } }, // one result per user
        { $sort: { total: -1 } } // the biggest spenders first
    ]);
    return await cursor.toArray(); // [{ _id: <the userId>, total: 1250 }, ...]
}
```

## Get entities

When the pipeline returns documents of a model, pass the class in `as`: each result is loaded as an instance, and its
[`@AfterLoad()` hooks](https://github.com/Pop-Code/nestjs-mongo/wiki/Lifecycle-hooks) run:

```ts
// in ProductService
async mostExpensive(): Promise<Product[]> {
    const cursor = this.products.aggregate(
        [{ $match: { stock: { $gt: 0 } } }, { $sort: { price: -1 } }, { $limit: 3 }],
        { as: Product }
    );
    return await cursor.toArray(); // 3 Product instances
}
```

## Good to know

- The pipeline runs in the session of the [transaction](https://github.com/Pop-Code/nestjs-mongo/wiki/Transactions) in progress, if any.
- For a model with a [`@DeletedAt()`](https://github.com/Pop-Code/nestjs-mongo/wiki/Soft-delete) property, a `$match` that removes the soft deleted
  documents is added at the start of the pipeline, unless you pass `withDeleted: true`.
- To load the relationships of entities with `$lookup`, use [`findWithRelationships()`](https://github.com/Pop-Code/nestjs-mongo/wiki/Loading-relationships#in-the-same-query).
- The other options are the ones of the driver (`allowDiskUse`, `maxTimeMS`, `hint`...).

Next: [Saving entities](https://github.com/Pop-Code/nestjs-mongo/wiki/Saving-entities)
