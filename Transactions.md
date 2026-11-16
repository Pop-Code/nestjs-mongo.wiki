Transactions require a replica set. With the mongodb driver, every operation of a transaction must receive the `session`.
nestjs-mongo can store the session in an async context instead, so every operation of the manager, of the repositories
and of the validators (`@IsUnique`, `@IsValidRelationship`) uses it automatically.

## `@Transactional()`

Decorate a method to run it in a transaction: every operation of the manager in the method (and in the methods it calls) uses the session of the transaction.
It is committed when the method resolves, and aborted when it throws:

```ts
import { Transactional } from 'nestjs-mongo';

@Injectable()
export class OrderService {
    constructor(
        @InjectEntityManager() private readonly em: EntityManager,
        private readonly invoiceService: InvoiceService
    ) {}

    @Transactional()
    async checkout(customerId: ObjectId) {
        const order = await this.em.save(Object.assign(new Order(), { customerId }));
        await this.invoiceService.create(order); // runs in the same transaction, even if it is @Transactional() too
        await this.em.deleteOne(Cart, { customerId });
        return order;
    }
}
```

- A `@Transactional()` method called in a transaction of the same connection runs in this transaction (no nested transaction).
- Options: `connectionName` (for a [named connection](https://github.com/Pop-Code/nestjs-mongo/wiki/Multiple-connections)), `transactionOptions` and `sessionOptions` of the driver.
- The method may run more than once: the driver retries the transaction on transient errors.

`em.withTransaction(fn, options)` does the same for a function, and returns its result:

```ts
const order = await this.em.withTransaction(async (session) => {
    return await this.em.save(Object.assign(new Order(), { customerId }));
});
```

## In a transaction function

```ts
await this.em.startSessionWithTransaction(
    async (session) => {
        const order = await this.em.save(Object.assign(new Order(), { customerId }));
        await this.em.save(Object.assign(new Invoice(), { orderId: order._id })); // @IsValidRelationship sees the order
        await this.em.deleteOne(Cart, { customerId });
    },
    { useContext: true }
);
```

- The function runs in `session.withTransaction()`: it is committed when it resolves, aborted when it throws, and retried by the driver on transient errors (so it must be safe to run again).
- `useContext: true` stores the session in a [session context](#the-session-context). Without it, pass `{ session }` to each operation yourself.
- Options: `transactionOptions` (read/write concern...) and `sessionOptions` of the driver.
- Run the operations one after the other (`await` each one). Do not use `Promise.all` inside a transaction: the driver does not support parallel operations on a session.
  The validators already queue their queries for this reason.

## The session context

The session is stored with Node's [`AsyncLocalStorage`](https://nodejs.org/api/async_context.html#class-asynclocalstorage):
everything called from the transaction function, sync or async, sees it, and concurrent requests never share it.

`startSessionWithTransaction(..., { useContext: true })` opens its own context for the duration of the transaction.
It works anywhere (an HTTP request, a CLI command, a queue consumer, a test), without any setup, and it does not change the session of an outer context.

## Sharing a session in a request

To set a session yourself (with the low level methods below) and share it with everything that handles a request, apply `SessionLoaderMiddleware`:
it runs each request in its own context.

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

Outside of a request, open a context with `runInSessionContext()`:

```ts
import { runInSessionContext } from 'nestjs-mongo';

await runInSessionContext(async () => {
    const session = em.getClient().startSession();
    em.setSessionContext(session);
    try {
        /* every operation here uses the session */
    } finally {
        em.clearSessionContext();
        await session.endSession();
    }
});
```

## Low level

`em.setSessionContext(session)`, `em.getSessionContext()` and `em.clearSessionContext()` manage the session of the current context directly,
if you start and end sessions yourself. `setSessionContext()` throws `No session context: ...` when the code does not run in a context
(`runInSessionContext()` or `SessionLoaderMiddleware`). `hasSessionContext()` tells whether the code runs in one.

Next: [Serialization](https://github.com/Pop-Code/nestjs-mongo/wiki/Serialization)
