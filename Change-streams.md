A [change stream](https://www.mongodb.com/docs/manual/changeStreams/) notifies your application of each change in a collection,
whatever made it (your application, another one, the shell). Change streams require a replica set.

Use them to react to changes: send a notification, update a cache, or sync another system.

## `watch()`

`watch()` opens a change stream on the collection of a model. The stream emits a `change` event for each change. The service below starts it when the
application starts:

```ts
import { Injectable, OnModuleInit } from '@nestjs/common';
import { EntityManager, EntityRepository, InjectEntityManager, InjectRepository } from 'nestjs-mongo';

@Injectable()
export class NewOrderListener implements OnModuleInit {
    constructor(
        @InjectRepository(Order) private readonly orders: EntityRepository<Order>,
        @InjectEntityManager() private readonly em: EntityManager
    ) {}

    onModuleInit() {
        // only the inserts, with the inserted document
        const stream = this.orders.watch([{ $match: { operationType: 'insert' } }], { fullDocument: 'updateLookup' });

        stream.on('change', (change) => {
            if (change.operationType === 'insert') {
                // the event holds a plain document: hydrate() loads it as an Order
                const order = this.em.hydrate(Order, change.fullDocument);
                console.log(`new order of ${order.total}`);
            }
        });
    }
}
```

The first argument is an aggregation pipeline that filters the events, the second the options of the driver. The stream stays open until you
call `stream.close()`, or until the application shuts down: the module closes the streams opened with `watch()`.

## `EntityService.subscribe()`

An [`EntityService`](https://github.com/Pop-Code/nestjs-mongo/wiki/Repositories-and-services) watches its collection, loads `fullDocument` as an entity
(its `@AfterLoad()` hooks run), and calls your callback with an event name made of the operation and the model: `onInsertOrder`, `onUpdateOrder`,
`onReplaceOrder`, `onDeleteOrder`...

Here, `OrderService` extends `EntityService<Order>` (see [Repositories and services](https://github.com/Pop-Code/nestjs-mongo/wiki/Repositories-and-services#entityservice)),
and `MailerService` is a service of your application that sends emails:

```ts
@Injectable()
export class OrderNotifier implements OnModuleInit {
    constructor(
        private readonly orderService: OrderService,
        private readonly mailer: MailerService
    ) {}

    onModuleInit() {
        this.orderService.subscribe((eventName, change) => {
            if (eventName === 'onInsertOrder' && change.operationType === 'insert') {
                void this.mailer.sendOrderConfirmation(change.fullDocument); // an Order instance
            }
        });
    }
}
```

The errors thrown by the callback are logged with the `nestjs-mongo` [debug](https://github.com/debug-js/debug) namespace (`DEBUG=nestjs-mongo*`), not rethrown.

Next: [Repositories and services](https://github.com/Pop-Code/nestjs-mongo/wiki/Repositories-and-services)
