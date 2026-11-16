Declare the indexes on the models: they are created when the models are registered, at startup.

## On a property

```ts
@Collection('products')
export class Product extends Entity {
    @Index() // { name: 1 }
    @IsString()
    name: string;

    @Index({ unique: true, sparse: true })
    @IsString()
    @IsOptional()
    barcode?: string;

    @Index({ expireAfterSeconds: 0 }) // TTL: the document is removed at this date
    @Field(() => Date)
    @IsDate()
    @IsOptional()
    expiresAt?: Date;

    @Index({ partialFilterExpression: { stock: { $gt: 0 } } }) // only the products in stock
    @IsInt()
    stock = 0;
}
```

## On the class

A compound index is declared on the class, with its `key`:

```ts
@Index({ key: { userId: 1, createdAt: -1 }, name: 'orders_by_user' })
@Collection('orders')
export class Order extends Entity {
    /* ... */
}
```

## Special indexes

Set the type in the `key`:

```ts
@Index({ key: { name: 'text', description: 'text' } }) // text search
@Index({ key: { location: '2dsphere' } }) // geospatial
@Collection('shops')
export class Shop extends Entity {
    /* ... */
}
```

## Options

The options are the ones of the driver [`IndexDescription`](https://mongodb.github.io/node-mongodb-native/7.0/interfaces/IndexDescription.html):
`key`, `name`, `unique`, `sparse`, `expireAfterSeconds`, `partialFilterExpression`, `collation`...

Some decorators also create an index:

| Decorator             | Index                                                   |
| --------------------- | ------------------------------------------------------- |
| `@IsUnique()`         | a unique index on the property (and its `keys`)         |
| `@Relationship()`     | an index on the property, named `<Class>_<property>_relationship` |

## Creation and synchronization

- The indexes of a model and of the classes it extends are created when the model is registered.
- An index that can not be created stops the application at startup, with an error. It happens when an index with the same key but other options exists.

| Module option        | Does                                                                                                                 |
| -------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `autoIndex: false`   | does not create the indexes                                                                                          |
| `syncIndexes: true`  | drops the indexes of the collection that are not declared, recreates the changed ones, then creates the missing ones |

The `EntityManager` can also do it on demand, for example from an admin command when `autoIndex` is off:

```ts
@Injectable()
export class IndexService {
    constructor(@InjectEntityManager() private readonly em: EntityManager) {}

    async rebuild() {
        await this.em.createIndexs(Product); // creates the declared indexes
        await this.em.syncIndexes(Product); // or: synchronizes them
        return this.em.getIndexDescriptions(Product); // the declared indexes, with their names
    }
}
```

Next: [Finding entities](https://github.com/Pop-Code/nestjs-mongo/wiki/Finding-entities)
