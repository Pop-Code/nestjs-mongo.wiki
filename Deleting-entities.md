This page shows how to delete entities, and what happens when you do: the hooks, the cascades, and the soft delete.

The examples are methods of the `OrderService` of [Aggregations](https://github.com/Pop-Code/nestjs-mongo/wiki/Aggregations), for the `Order` model of
[Models](https://github.com/Pop-Code/nestjs-mongo/wiki/Models):

```ts
@Injectable()
export class OrderService {
    // the repository of the Order model
    constructor(@InjectRepository(Order) private readonly orders: EntityRepository<Order>) {}
}
```

## Delete one entity

`deleteOne()` deletes the first order that matches the filter. It returns the count of deleted documents: `1`, or `0` when no order matches
(it is not an error):

```ts
// in OrderService
async cancel(id: ObjectId): Promise<void> {
    const result = await this.orders.deleteOne({ _id: id, status: 'pending' });
    if (result.deletedCount === 0) {
        throw new NotFoundException('No pending order with this id');
    }
}
```

## Delete many entities

`deleteMany()` deletes all the orders that match the filter:

```ts
// in OrderService
async purgeAbandoned(before: Date): Promise<number> {
    const result = await this.orders.deleteMany({ status: 'pending', createdAt: { $lt: before } });
    return result.deletedCount;
}
```

## Delete and get the entity

`findOneAndDelete()` deletes the first order that matches, and returns it, for example to answer with the deleted order. It returns `undefined`
when no order matches:

```ts
// in OrderService
async remove(id: ObjectId): Promise<Order | undefined> {
    return await this.orders.findOneAndDelete({ _id: id });
}
```

## What happens during a delete

`deleteOne()` and `deleteMany()` work in five steps:

1. they find the matching entities,
2. they run the [`@BeforeDelete()` hooks](https://github.com/Pop-Code/nestjs-mongo/wiki/Lifecycle-hooks) of each entity,
3. they delete the documents (or [soft delete](https://github.com/Pop-Code/nestjs-mongo/wiki/Soft-delete) them, for a model with a `@DeletedAt()` property),
4. they delete the related entities, when a relationship has a [cascade](https://github.com/Pop-Code/nestjs-mongo/wiki/Cascade-delete),
5. they run the `@AfterDelete()` hooks of each entity.

`findOneAndDelete()` deletes the document first, in one step, then runs steps 4 and 5: the `@BeforeDelete()` hooks do not run.

A delete with cascades writes in several collections. If it fails in the middle, some documents are deleted and others are not:
run it in a [transaction](https://github.com/Pop-Code/nestjs-mongo/wiki/Transactions) to delete all or nothing.

## Options

The second argument takes options:

```ts
// in OrderService
await this.orders.deleteOne({ _id: id }, { skipHooks: true });
```

| Option         | Does                                                                     |
| -------------- | ------------------------------------------------------------------------ |
| `hard`         | removes the documents of a model with a `@DeletedAt()` property, instead of soft deleting them |
| `withDeleted`  | also matches the soft deleted documents                                  |
| `skipHooks`    | does not run the hooks                                                   |
| driver options | the `DeleteOptions` of the driver                                        |

Next: [Soft delete](https://github.com/Pop-Code/nestjs-mongo/wiki/Soft-delete)
