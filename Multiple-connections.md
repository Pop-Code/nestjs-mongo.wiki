Give a `connectionName` to each additional connection, and use the same name everywhere you use that connection.

## Register the connections

```ts
@Module({
    imports: [
        MongoModule.forRoot({ uri: 'mongodb://localhost:27017/shop' }), // the default connection
        MongoModule.forRoot({ connectionName: 'analytics', uri: 'mongodb://analytics:27017/analytics' }),

        MongoModule.forFeature({ models: [User, Product, Order] }), // on the default connection
        MongoModule.forFeature({ connectionName: 'analytics', models: [PageView] })
    ]
})
export class AppModule {}
```

## Inject from a named connection

```ts
@Injectable()
export class StatsService {
    constructor(
        @InjectRepository(PageView, 'analytics') private readonly pageViews: EntityRepository<PageView>,
        @InjectEntityManager('analytics') private readonly analytics: EntityManager,
        @InjectMongoClient('analytics') private readonly analyticsClient: MongoClient
    ) {}

    @Transactional({ connectionName: 'analytics' }) // a transaction of the analytics connection
    async record(path: string) {
        await this.pageViews.save(Object.assign(new PageView(), { path }));
    }
}
```

## Rules

- A model belongs to one connection: register it with a single `forFeature()`.
- Relationships, cascades, transactions and validators (`@IsUnique`, `@IsValidRelationship`) work within a connection.
  A relationship can not reference a model of another connection.
- The [route parameter pipes](https://github.com/Pop-Code/nestjs-mongo/wiki/Route-parameter-pipes) query the connection of the model.
- The injection tokens are `getEntityManagerToken(name)`, `getEntityRepositoryToken(model.name, name)`, `getConnectionToken(name)` and `getConfigToken(name)`,
  for example to override them in tests.

Next: [Models](https://github.com/Pop-Code/nestjs-mongo/wiki/Models)
