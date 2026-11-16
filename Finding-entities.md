This page shows how to read entities from the database: one entity, a list, a count, or the distinct values of a property.

## Where the examples run

You read the entities of a model with its **repository**. The module creates one repository per model registered with
`MongoModule.forFeature()`, and you inject it in your services with `@InjectRepository(Model)`.

The examples of this page are methods of a `ProductService`, for the `Product` model of [Models](https://github.com/Pop-Code/nestjs-mongo/wiki/Models):

```ts
import { Injectable } from '@nestjs/common';
import { ObjectId } from 'mongodb';
import { EntityRepository, InjectRepository } from 'nestjs-mongo';

import { Product } from './product.entity';

@Injectable()
export class ProductService {
    // the repository of the Product model, injected by the module
    constructor(@InjectRepository(Product) private readonly products: EntityRepository<Product>) {}
}
```

`this.products` is that repository in all the examples below. Each method receives a filter: a plain mongodb filter, typed with the model,
so TypeScript checks the property names and the value types.

## Find one entity

Add these methods to `ProductService`.

**By `_id`.** `findById()` takes an `ObjectId` or its hex string (from a url), and returns the `Product`, or `undefined` when no product has this `_id`:

```ts
async findById(id: ObjectId | string): Promise<Product | undefined> {
    return await this.products.findById(id);
}
```

**By a filter.** `findOne()` returns the first product that matches the filter. The second argument takes the options of the driver, like `sort`:

```ts
async findCheapest(): Promise<Product | undefined> {
    return await this.products.findOne({ stock: { $gt: 0 } }, { sort: { price: 1 } });
}
```

**When it must exist.** `findOneOrFail()` throws an `EntityNotFoundException` instead of returning `undefined`. It is a NestJS `NotFoundException`:
thrown from a controller, the client gets a `404 Not Found`, without any `if` in your code:

```ts
async get(id: ObjectId): Promise<Product> {
    return await this.products.findOneOrFail({ _id: id });
}
```

## Find several entities

**A list.** `find()` returns a cursor of the driver: call `toArray()` to get the products. The options of the driver limit and sort the list:

```ts
async findByTag(tag: string): Promise<Product[]> {
    const cursor = await this.products.find({ tags: tag }, { sort: { price: 1 }, limit: 20 });
    return await cursor.toArray();
}
```

**A list of ids.** `findByIds()` returns the products of the ids that exist (a missing id is not an error):

```ts
async findSelection(ids: ObjectId[]): Promise<Product[]> {
    return await this.products.findByIds(ids);
}
```

**A large list.** `toArray()` loads all the products in memory. To process many documents, iterate the cursor instead: it loads them by batches,
one `Product` at a time in the loop:

```ts
async tagSoldOut(): Promise<void> {
    for await (const product of await this.products.find({ stock: 0 })) {
        // one product at a time
        await this.products.patch(product, { tags: [...product.tags, 'sold-out'] });
    }
}
```

## Count and check

```ts
async isSkuUsed(sku: string): Promise<boolean> {
    return await this.products.exists({ sku }); // true when a product matches
}

async countInStock(): Promise<number> {
    return await this.products.count({ stock: { $gt: 0 } }); // the products that match the filter
}

async countAll(): Promise<number> {
    return await this.products.estimatedCount(); // all the products, read from the collection metadata (fast, no filter)
}

async listTags(): Promise<string[]> {
    return await this.products.distinct('tags', { stock: { $gt: 0 } }); // each tag once: ['summer', 'sale', ...]
}
```

## Load only some properties

A projection loads only the properties you ask for, which is faster for large documents. The other properties of the entity keep their default value:

```ts
async listNames(): Promise<Product[]> {
    const cursor = await this.products.find({}, { projection: { name: 1 } }); // only _id and name are loaded
    return await cursor.toArray();
}
```

Use these entities to read only. Do not save them: `save()` writes every property (so the default values over the real ones), and the validation fails on
the properties that are not loaded. To change a product, load it whole, or use an [atomic update](https://github.com/Pop-Code/nestjs-mongo/wiki/Atomic-updates).

## Several models in one service

The repository works with one model. To work with several models, inject the `EntityManager` of the connection: it has the same methods,
with the model as first argument:

```ts
@Injectable()
export class DashboardService {
    constructor(@InjectEntityManager() private readonly em: EntityManager) {}

    async summary(userId: ObjectId) {
        const user = await this.em.findOneOrFail(User, { _id: userId });
        const orders = await (await this.em.find(Order, { userId })).toArray();
        return { user, orders };
    }
}
```

## Good to know

- The queries run in the session of the [transaction](https://github.com/Pop-Code/nestjs-mongo/wiki/Transactions) in progress, if any.
- They ignore the [soft deleted](https://github.com/Pop-Code/nestjs-mongo/wiki/Soft-delete) documents, unless you pass `{ withDeleted: true }`.
- The [`@AfterLoad()` hooks](https://github.com/Pop-Code/nestjs-mongo/wiki/Lifecycle-hooks) run on each loaded entity.

Next: [Pagination](https://github.com/Pop-Code/nestjs-mongo/wiki/Pagination)
