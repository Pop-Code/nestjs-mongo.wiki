## Static options

```ts
MongoModule.forRoot({
    uri: 'mongodb://localhost:27017/shop',
    maxPoolSize: 20 // any option of the driver
});
```

## Options from a provider

Use `forRootAsync()` when the options come from another provider, for example `@nestjs/config`. Choose one of three forms:

```ts
// a factory
MongoModule.forRootAsync({
    imports: [ConfigModule],
    inject: [ConfigService],
    useFactory: (config: ConfigService) => ({ uri: config.getOrThrow('MONGO_URI') })
});
```

```ts
// a class, created by the module
@Injectable()
export class MongoConfig implements MongoOptionsFactory {
    constructor(private readonly config: ConfigService) {}

    createMongoOptions(): MongoModuleOptions {
        return { uri: this.config.getOrThrow('MONGO_URI') };
    }
}

MongoModule.forRootAsync({ imports: [ConfigModule], useClass: MongoConfig });
```

```ts
// an existing provider, exported by an imported module
MongoModule.forRootAsync({ imports: [MongoConfigModule], useExisting: MongoConfig });
```

## All the options

The options are every [`MongoClientOptions`](https://mongodb.github.io/node-mongodb-native/7.0/interfaces/MongoClientOptions.html) of the driver, plus:

| Option             | Default                       | Does                                                                                                                  |
| ------------------ | ----------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `uri`              | required                      | the connection string, with the database name                                                                         |
| `exceptionFactory` | an `EntityValidationException` | builds the error thrown when an entity is not valid, see [Validation](https://github.com/Pop-Code/nestjs-mongo/wiki/Validation) |
| `autoIndex`        | `true`                        | creates the indexes of the models when they are registered, see [Indexes](https://github.com/Pop-Code/nestjs-mongo/wiki/Indexes) |
| `syncIndexes`      | `false`                       | also drops the indexes that are not declared, and recreates the changed ones                                          |
| `schemaValidation` | not set                       | sets a `$jsonSchema` validator on the collections, see [Validation](https://github.com/Pop-Code/nestjs-mongo/wiki/Validation#schema-validation) |
| `migrations`       | not set                       | the [migrations](https://github.com/Pop-Code/nestjs-mongo/wiki/Migrations) of the connection                           |
| `migrationsRun`    | `false`                       | runs the pending migrations when the module starts                                                                    |
| `connectionName`   | the default connection        | the name of the connection, see [Multiple connections](https://github.com/Pop-Code/nestjs-mongo/wiki/Multiple-connections) |

## What you can inject

| Decorator                          | Injects                                                                  |
| ---------------------------------- | ------------------------------------------------------------------------ |
| `@InjectRepository(User)`          | the `EntityRepository` of a model (alias of `@InjectEntityRepository`)   |
| `@InjectEntityManager()`           | the `EntityManager` of the connection, to work with several models       |
| `@InjectMongoClient()`             | the `MongoClient` of the driver                                          |

Next: [Multiple connections](https://github.com/Pop-Code/nestjs-mongo/wiki/Multiple-connections)
