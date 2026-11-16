## Delete one or many

```ts
const result = await this.orders.deleteOne({ _id: id });
result.deletedCount; // 1, or 0 when no document matches

await this.orders.deleteMany({ status: 'pending', createdAt: { $lt: lastMonth } });
```

## Delete and get the entity

```ts
const order = await this.orders.findOneAndDelete({ _id: id }); // the deleted Order, or undefined
```

## What happens

`deleteOne()` and `deleteMany()`:

1. find the matching entities,
2. run their [`@BeforeDelete()` hooks](https://github.com/Pop-Code/nestjs-mongo/wiki/Lifecycle-hooks),
3. delete them by `_id` (or [soft delete](https://github.com/Pop-Code/nestjs-mongo/wiki/Soft-delete) them),
4. delete their [cascades](https://github.com/Pop-Code/nestjs-mongo/wiki/Cascade-delete),
5. run their `@AfterDelete()` hooks.

`findOneAndDelete()` deletes the document in one step, then runs the cascades and the `@AfterDelete()` hooks (there is no entity before the delete).

A delete with cascades writes in several collections: run it in a [transaction](https://github.com/Pop-Code/nestjs-mongo/wiki/Transactions) to make it atomic.

## Options

| Option         | Does                                                                     |
| -------------- | ------------------------------------------------------------------------ |
| `hard`         | removes the documents of a model with a `@DeletedAt()` property          |
| `withDeleted`  | also matches the soft deleted documents                                  |
| `skipHooks`    | does not run the hooks                                                   |
| driver options | the `DeleteOptions` of the driver                                        |

Next: [Soft delete](https://github.com/Pop-Code/nestjs-mongo/wiki/Soft-delete)
