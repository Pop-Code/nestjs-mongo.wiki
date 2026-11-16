A [change stream](https://www.mongodb.com/docs/manual/changeStreams/) notifies your application of each change in a collection,
whatever made it (your application, another one, the shell). Change streams require a replica set.

## `watch()`

`watch()` opens a native change stream on the collection of a model:

```ts
const stream = this.orders.watch([{ $match: { operationType: 'insert' } }], { fullDocument: 'updateLookup' });

stream.on('change', (change) => {
    if (change.operationType === 'insert') {
        const order = this.em.hydrate(Order, change.fullDocument); // the event holds a plain document
    }
});

await stream.close(); // when you do not need it anymore
```

The streams opened with `watch()` are also closed when the application shuts down.

## `EntityService.subscribe()`

An [`EntityService`](https://github.com/Pop-Code/nestjs-mongo/wiki/Repositories-and-services) watches its collection, loads `fullDocument` as an entity
(its `@AfterLoad()` hooks run), and calls your callback with an event name made of the operation and the model: `onInsertOrder`, `onUpdateOrder`,
`onReplaceOrder`, `onDeleteOrder`...

```ts
@Injectable()
export class OrderNotifier implements OnModuleInit {
    constructor(
        private readonly orderService: OrderService, // an EntityService<Order>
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
