Three ways to load the entities a relationship references. Pick the one that fits how many entities you have.

| You have                     | Use                         | Queries                       |
| ---------------------------- | --------------------------- | ----------------------------- |
| one entity                   | `getRelationship(s)()`      | one per relationship          |
| a list of entities           | `populate()`                | one per related model         |
| a filter                     | `findWithRelationships()`   | one aggregation for everything |

## For one entity

```ts
const order = await this.orders.findOneOrFail({ _id: id });

const user = await this.orders.getRelationship<User>(order, 'userId'); // User | undefined
const products = await this.orders.getRelationships<Product>(order, 'productIds'); // Product[]
```

- `getRelationship()` is for a single relationship, `getRelationships()` for an `isArray` one. Using the wrong one throws an error.
- An empty property gives `undefined` / `[]`. `getRelationships()` returns only the entities that exist.
- The property name is checked by TypeScript: it must be a property of the entity.

## For a list of entities

Loading the user of each order would run one query per order. `populate()` runs one query per related model, and returns the related entities
by the hex string of their `_id`:

```ts
const orders = await (await this.orders.find({ status: 'paid' })).toArray();
const users = await this.orders.populate<User>(orders, 'userId'); // Map<string, User>

for (const order of orders) {
    const user = users.get(order.userId.toHexString());
}
```

It works with `isArray` relationships (all the ids of all the entities) and with [dynamic types](https://github.com/Pop-Code/nestjs-mongo/wiki/Relationships#dynamic-types).

## In the same query

`findWithRelationships()` finds the entities that match a filter and loads their relationships, in one aggregation (`$lookup`):

```ts
const results = await this.orders.findWithRelationships({ status: 'paid' }, ['userId', 'productIds'], {
    sort: { createdAt: -1 },
    limit: 20
});

for (const { entity, relationships } of results) {
    entity; // the Order
    if (relationships.userId instanceof User) {
        relationships.userId.email; // a User, typed after the instanceof check
    }
    relationships.productIds; // the list of the Products that exist
}
```

- A single relationship is the entity, or `undefined`. An `isArray` relationship is a list.
- The related entities are instances of their models: use `instanceof` to get their type.
- Options: `sort`, `skip`, `limit`, and `withDeleted` (the [soft deleted](https://github.com/Pop-Code/nestjs-mongo/wiki/Soft-delete) related documents are ignored otherwise).
- The relationships must have a static type: use `populate()` for the dynamic types.

Next: [Cascade delete](https://github.com/Pop-Code/nestjs-mongo/wiki/Cascade-delete)
