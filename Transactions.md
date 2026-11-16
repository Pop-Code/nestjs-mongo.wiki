A transaction groups several writes: they are all committed, or none is. Transactions require a replica set.

With the driver, every operation of a transaction must receive the session. nestjs-mongo keeps the session in an async context instead:
the repositories, the entity manager and the validators use it without passing it around.

## `@Transactional()`

Decorate a method to run it in a transaction. It is committed when the method resolves, and aborted when it throws:

```ts
import { Transactional } from 'nestjs-mongo';

@Injectable()
export class OrderService {
    constructor(
        @InjectRepository(Order) private readonly orders: EntityRepository<Order>,
        @InjectRepository(Product) private readonly products: EntityRepository<Product>
    ) {}

    @Transactional()
    async checkout(userId: ObjectId, productIds: ObjectId[]): Promise<Order> {
        for (const productId of productIds) {
            const product = await this.products.findOneAndUpdate(
                { _id: productId, stock: { $gt: 0 } },
                { $inc: { stock: -1 } }
            );
            if (product === undefined) {
                throw new ConflictException('A product is out of stock'); // aborts: no stock is changed
            }
        }
        return await this.orders.save(Object.assign(new Order(), { userId, productIds }));
    }
}
```

| Option               | Does                                                                                           |
| -------------------- | ---------------------------------------------------------------------------------------------- |
| `connectionName`     | runs the transaction on a [named connection](https://github.com/Pop-Code/nestjs-mongo/wiki/Multiple-connections) |
| `transactionOptions` | the `TransactionOptions` of the driver (read and write concern...)                             |
| `sessionOptions`     | the `ClientSessionOptions` of the driver                                                       |

A `@Transactional()` method called inside a transaction of the same connection joins it: there is one transaction.

## `withTransaction()`

When only a part of a method must be in a transaction, or when the code is not in a class, use `withTransaction()` of the
`EntityManager`: it runs a function in a transaction and returns its result. Here, the `OrderService` above also receives the manager:

```ts
@Injectable()
export class OrderService {
    constructor(
        @InjectRepository(Order) private readonly orders: EntityRepository<Order>,
        @InjectRepository(Product) private readonly products: EntityRepository<Product>,
        @InjectEntityManager() private readonly em: EntityManager
    ) {}

    async buyNow(userId: ObjectId, productId: ObjectId): Promise<Order> {
        const order = await this.em.withTransaction(async () => {
            await this.products.updateOne({ _id: productId }, { $inc: { stock: -1 } });
            return await this.orders.save(Object.assign(new Order(), { userId, productIds: [productId] }));
        });
        // the transaction is committed here
        return order;
    }
}
```

## Rules

- **The function may run more than once**: the driver retries the transaction on transient errors. Do not send emails or call other services inside;
  do it after the transaction.
- **Run the operations one after the other** (`await` each one). Do not use `Promise.all` on the writes of a transaction: the driver does not support
  parallel operations on a session. The validators already run their queries one after the other.
- The writes of the [native collection](https://github.com/Pop-Code/nestjs-mongo/wiki/Finding-entities) need the `session` option:
  `await collection.insertOne(doc, { session })` (the function receives the session).

## Sharing a session in a request

The context of a transaction exists only while the transaction runs. To set a session yourself and share it with everything that handles a request,
apply `SessionLoaderMiddleware`: it runs each request in its own context.

```ts
import { MiddlewareConsumer, Module, NestModule } from '@nestjs/common';
import { SessionLoaderMiddleware } from 'nestjs-mongo';

@Module({/* ... */})
export class AppModule implements NestModule {
    configure(consumer: MiddlewareConsumer) {
        consumer.apply(SessionLoaderMiddleware).forRoutes('*path'); // '*' with NestJS 10
    }
}
```

Then, in a service called during the request (with the `EntityManager` injected as `this.em`), set the session of the context.
Every operation of the manager and of the repositories during this request then uses it:

```ts
// in a service that injects @InjectEntityManager() private readonly em: EntityManager
async runInRequestTransaction(work: () => Promise<void>): Promise<void> {
    const session = this.em.getClient().startSession();
    this.em.setSessionContext(session); // the operations of this request now use the session
    try {
        await session.withTransaction(work);
    } finally {
        this.em.clearSessionContext();
        await session.endSession();
    }
}
```

Outside of a request (a script, a queue consumer), open a context with `runInSessionContext(async () => { ... })`.

The methods of the `EntityManager` (`em` is the manager) and the functions of the module:

| Method or function                 | Does                                                                                     |
| ---------------------------------- | ---------------------------------------------------------------------------------------- |
| `em.setSessionContext(session)`    | sets the session of the current context (throws `No session context` outside of one)    |
| `em.getSessionContext()`           | the `{ session }` of the current context, or `undefined`                                 |
| `em.clearSessionContext()`         | removes the session of the current context                                               |
| `runInSessionContext(fn)`          | runs `fn` in a new context                                                               |
| `hasSessionContext()`              | tells whether the code runs in a context                                                 |

`em.startSessionWithTransaction(fn, { useContext: true })` is the lower level form of `withTransaction()`: it returns the session instead of the result.

Next: [Change streams](https://github.com/Pop-Code/nestjs-mongo/wiki/Change-streams)
