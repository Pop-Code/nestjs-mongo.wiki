Three ways to load the entities a relationship references. Pick the one that fits how many entities you have.

| You have                     | Use                         | Queries                       |
| ---------------------------- | --------------------------- | ----------------------------- |
| one entity                   | `getRelationship(s)()`      | one per relationship          |
| a list of entities           | `populate()`                | one per related model         |
| a filter                     | `findWithRelationships()`   | one aggregation for everything |

An `Order` of [Models](https://github.com/Pop-Code/nestjs-mongo/wiki/Models) stores a `userId` and a list of `productIds`, not the user and the products.
To show an order with its user and its products, you load them. The examples are methods of the `OrderService` of
[Aggregations](https://github.com/Pop-Code/nestjs-mongo/wiki/Aggregations) (`this.orders` is the repository of the `Order` model).

## For one entity

`getRelationship()` loads the entity of a property, `getRelationships()` the entities of a list:

```ts
// in OrderService
async details(id: ObjectId) {
    const order = await this.orders.findOneOrFail({ _id: id });
    const user = await this.orders.getRelationship<User>(order, 'userId'); // User | undefined
    const products = await this.orders.getRelationships<Product>(order, 'productIds'); // Product[]
    return { order, user, products };
}
```

- `getRelationship()` is for a single relationship, `getRelationships()` for an `isArray` one. Using the wrong one throws an error.
- An empty property gives `undefined` / `[]`. `getRelationships()` returns only the entities that exist.
- The property name is checked by TypeScript: it must be a property of the entity.

## For a list of entities

Loading the user of each order would run one query per order. `populate()` runs one query per related model, and returns the related entities
by the hex string of their `_id`:

```ts
// in OrderService
async paidOrdersWithUsers() {
    const orders = await (await this.orders.find({ status: 'paid' })).toArray();
    const users = await this.orders.populate<User>(orders, 'userId'); // one query for all the users: Map<string, User>

    return orders.map((order) => ({
        order,
        user: users.get(order.userId.toHexString()) // the user of this order
    }));
}
```

It works with `isArray` relationships (all the ids of all the entities) and with [dynamic types](https://github.com/Pop-Code/nestjs-mongo/wiki/Relationships#dynamic-types).

## In the same query

`findWithRelationships()` finds the entities that match a filter and loads their relationships, in one aggregation (`$lookup`):

```ts
// in OrderService
async latestPaidOrders() {
    const results = await this.orders.findWithRelationships(
        { status: 'paid' }, // the filter of the orders
        ['userId', 'productIds'], // the relationships to load
        { sort: { createdAt: -1 }, limit: 20 }
    );

    return results.map(({ entity, relationships }) => ({
        order: entity, // the Order
        // a User, or undefined: instanceof checks it and gives its type
        email: relationships.userId instanceof User ? relationships.userId.email : undefined,
        products: relationships.productIds // the Products of the order that exist
    }));
}
```

- A single relationship is the entity, or `undefined`. An `isArray` relationship is a list.
- The related entities are instances of their models: use `instanceof` to get their type.
- Options: `sort`, `skip`, `limit`, and `withDeleted` (the [soft deleted](https://github.com/Pop-Code/nestjs-mongo/wiki/Soft-delete) related documents are ignored otherwise).
- The relationships must have a static type: use `populate()` for the dynamic types.

Next: [Cascade delete](https://github.com/Pop-Code/nestjs-mongo/wiki/Cascade-delete)
