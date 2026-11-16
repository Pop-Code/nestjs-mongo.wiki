## Repositories

Each model registered with `forFeature()` has an `EntityRepository`. Inject it with the model:

```ts
constructor(@InjectRepository(Product) private readonly products: EntityRepository<Product>) {}
```

Its methods, by guide:

| Guide                                                                                     | Methods                                                                                     |
| ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| [Finding entities](https://github.com/Pop-Code/nestjs-mongo/wiki/Finding-entities)       | `find`, `findOne`, `findById`, `findByIds`, `findOneOrFail`, `exists`, `count`, `estimatedCount`, `distinct` |
| [Pagination](https://github.com/Pop-Code/nestjs-mongo/wiki/Pagination)                   | `paginate`, `paginateByCursor`                                                              |
| [Aggregations](https://github.com/Pop-Code/nestjs-mongo/wiki/Aggregations)               | `aggregate`                                                                                 |
| [Saving entities](https://github.com/Pop-Code/nestjs-mongo/wiki/Saving-entities)         | `save`, `patch`, `insertMany`, `saveMany`                                                   |
| [Atomic updates](https://github.com/Pop-Code/nestjs-mongo/wiki/Atomic-updates)           | `updateOne`, `updateMany`, `findOneAndUpdate`, `upsert`, `bulkWrite`                        |
| [Deleting entities](https://github.com/Pop-Code/nestjs-mongo/wiki/Deleting-entities)     | `deleteOne`, `deleteMany`, `findOneAndDelete`, `restore`                                    |
| [Loading relationships](https://github.com/Pop-Code/nestjs-mongo/wiki/Loading-relationships) | `getRelationship`, `getRelationships`, `populate`, `findWithRelationships`              |
| [Change streams](https://github.com/Pop-Code/nestjs-mongo/wiki/Change-streams)           | `watch`                                                                                     |
| [Serialization](https://github.com/Pop-Code/nestjs-mongo/wiki/Serialization)             | `fromPlain`, `merge`                                                                        |
| [Validation](https://github.com/Pop-Code/nestjs-mongo/wiki/Validation)                   | `validate`                                                                                  |

`getCollection()` returns the native collection of the driver, and `getEm()` the entity manager.

## Custom repositories

Extend `EntityRepository` to keep the queries of a model in one place:

```ts
import { EntityRepository } from 'nestjs-mongo';

export class ProductRepository extends EntityRepository<Product> {
    async findInStock(tag: string) {
        return await (await this.find({ tags: tag, stock: { $gt: 0 } }, { sort: { price: 1 } })).toArray();
    }
}
```

Register it with the model, and inject it with the model as token:

```ts
@Module({
    imports: [MongoModule.forFeature({ models: [{ model: Product, repository: ProductRepository }] })]
})
export class ProductModule {}

@Injectable()
export class CatalogService {
    constructor(@InjectRepository(Product) private readonly products: ProductRepository) {}
}
```

## The entity manager

The repositories delegate to the `EntityManager` of the connection. Inject it to work with several models in one service:
it has the same methods, with the model as first argument.

```ts
@Injectable()
export class AccountService {
    constructor(@InjectEntityManager() private readonly em: EntityManager) {}

    async account(userId: ObjectId) {
        const user = await this.em.findOneOrFail(User, { _id: userId }); // the model is the first argument
        const orders = await (await this.em.find(Order, { userId })).toArray();
        return { user, orders };
    }
}
```

## `EntityService`

`EntityService` is an optional base class for the CRUD services of a REST API:

```ts
import { EntityService } from 'nestjs-mongo';

@Injectable()
export class ProductService extends EntityService<Product, ProductRepository> {
    constructor(@InjectRepository(Product) protected readonly repository: ProductRepository) {
        super();
    }
}
```

| Method                       | Does                                                                                             |
| ---------------------------- | ------------------------------------------------------------------------------------------------ |
| `create(data, save?)`        | creates an entity from plain data with `fromPlain()`, and saves it when `save` is true           |
| `get(id)`                    | finds an entity by `_id`, throws a `NotFoundException`                                           |
| `list(filter, ResponseType)` | a page of entities from a [`Filter`](https://github.com/Pop-Code/nestjs-mongo/wiki/Pagination#from-a-query-string) |
| `update(id, data, save?)`    | merges `data` into the entity, and writes only the properties of `data` with `patch()` when `save` is true |
| `delete(id)`                 | deletes an entity by `_id`, throws a `NotFoundException`                                         |
| `subscribe(callback)`        | see [Change streams](https://github.com/Pop-Code/nestjs-mongo/wiki/Change-streams#entityservicesubscribe) |
| `addHistory(entity, action)` | adds an action to the `history` of an entity that has a `HistoryActions` history                 |

```ts
@Controller('products')
export class ProductController {
    constructor(private readonly productService: ProductService) {}

    @Post()
    async create(@Body() body: CreateProductDto) {
        return (await this.productService.create(body, true)).serialize();
    }

    @Patch(':id')
    async update(@Param('id', ObjectIdPipe) id: ObjectId, @Body() body: UpdateProductDto) {
        return (await this.productService.update(id, body, true)).serialize();
    }
}
```

Next: [Route parameter pipes](https://github.com/Pop-Code/nestjs-mongo/wiki/Route-parameter-pipes)
