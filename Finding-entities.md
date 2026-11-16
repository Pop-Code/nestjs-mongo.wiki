The repository of a model finds its entities. The filters and the options are the ones of the mongodb driver, typed with the model.

```ts
constructor(@InjectRepository(Product) private readonly products: EntityRepository<Product>) {}
```

## One entity

```ts
const product = await this.products.findById(id); // an ObjectId or its hex string: Product | undefined
const cheap = await this.products.findOne({ price: { $lt: 10 } }, { sort: { price: 1 } }); // Product | undefined
const sku = await this.products.findOneOrFail({ sku: 'TSHIRT-01' }); // Product, or a 404 EntityNotFoundException
```

## Several entities

```ts
const cursor = await this.products.find({ tags: 'summer' }, { sort: { price: 1 }, limit: 20 });
const summer = await cursor.toArray(); // Product[]

const selected = await this.products.findByIds([id1, id2]); // Product[], only the ones that exist
```

`find()` returns the native `FindCursor` of the driver, mapped to `Product` instances. Iterate it to process many documents without loading them all:

```ts
for await (const product of await this.products.find({ stock: 0 })) {
    // one Product at a time
}
```

## Counts and values

```ts
await this.products.exists({ sku: 'TSHIRT-01' }); // boolean
await this.products.count({ stock: { $gt: 0 } }); // the documents that match the filter
await this.products.estimatedCount(); // all the documents, from the collection metadata (fast)
await this.products.distinct('tags', { stock: { $gt: 0 } }); // ['summer', 'sale', ...]
```

## Projections

A projection loads only some properties. The other properties of the entity have their default value:

```ts
const names = await this.products.findOne({ _id: id }, { projection: { name: 1 } }); // name and _id
```

Use projections to read. Do not write an entity loaded with a projection: `save()` writes every property (and so the default values),
and `save()` / `patch()` validate the whole entity (and its missing required properties fail).
Load the whole entity, or use an [atomic update](https://github.com/Pop-Code/nestjs-mongo/wiki/Atomic-updates).

## With the entity manager

The `EntityManager` has the same methods, with the model as first argument:

```ts
constructor(@InjectEntityManager() private readonly em: EntityManager) {}

await this.em.findById(Product, id);
await this.em.find(Order, { userId: user._id });
```

## Good to know

- The queries run in the session of the [transaction](https://github.com/Pop-Code/nestjs-mongo/wiki/Transactions) of the context.
- They ignore the [soft deleted](https://github.com/Pop-Code/nestjs-mongo/wiki/Soft-delete) documents unless you pass `withDeleted: true`.
- The [`@AfterLoad()` hooks](https://github.com/Pop-Code/nestjs-mongo/wiki/Lifecycle-hooks) run on each loaded entity.

Next: [Pagination](https://github.com/Pop-Code/nestjs-mongo/wiki/Pagination)
