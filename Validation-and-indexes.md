## Validation on save

`save()`, `patch()` and `insertMany()` validate the entity with class-validator before writing it:

- with `whitelist: true`: properties without a class-validator decorator are not written (use `@Allow()` to keep one without rules),
- when it is invalid, they throw `exceptionFactory(errors)`. By default it is an `EntityValidationException`, a NestJS `BadRequestException`
  (`400`) whose `errors` property holds the `ValidationError[]`. Set your own factory in the module options:

```ts
MongoModule.forRoot({
    uri: 'mongodb://localhost:27017/my-app',
    exceptionFactory: (errors) => new UnprocessableEntityException(errors)
});
```

Per call options:

```ts
await em.save(entity, { skipValidation: true });
await em.save(entity, { validatorOptions: { groups: ['admin'], skipMissingProperties: true } });
```

You can also validate without saving: `await em.validate(entity)` returns the errors, `await em.validate(entity, {}, true)` throws them.

## `@IsUnique`

Checks that no other entity has the same value, and creates a unique index on the property:

```ts
@Collection('users')
export class User extends Entity {
    @IsEmail()
    @IsUnique()
    email: string;

    // unique per tenant: compound unique index { slug: 1, tenantId: 1 }
    @IsString()
    @IsUnique({ keys: ['tenantId'] })
    slug: string;

    @TypeObjectId()
    tenantId: ObjectId;
}
```

| Option    | Does                                                                        |
| --------- | --------------------------------------------------------------------------- |
| `keys`    | other properties of a compound unique key                                   |
| `sparse`  | creates a sparse index, and treats an empty key as "the key does not exist" |
| `noIndex` | validates only, without creating the index                                  |

plus every class-validator option (`message`, `groups`...). The check ignores the entity itself (on update), counts the soft deleted documents (like the index),
and runs in the session of the context ([Transactions](https://github.com/Pop-Code/nestjs-mongo/wiki/Transactions)).

The validation gives a readable error, but it can not prevent a race between two concurrent saves: keep the index (the default), it is what guarantees uniqueness.
A write rejected by the index throws a `DuplicateKeyException` (`409 Conflict`).

## `@Index`

Declares an index on a property, or a compound index on the class:

```ts
@Index({ key: { name: 1, date: -1 }, name: 'events_by_name' }) // compound index, on the class
@Collection('events')
export class Event extends Entity {
    @Index() // { name: 1 }
    @IsString()
    name: string;

    @Index({ unique: true, sparse: true })
    @IsString()
    @IsOptional()
    externalId?: string;

    @Index({ expireAfterSeconds: 3600 }) // TTL index
    @IsDate()
    @Field(() => Date)
    expiresAt: Date;

    @Index({ key: { location: '2dsphere' } }) // geospatial index (also 'text', 'hashed')
    @IsOptional()
    @Allow()
    location?: { type: 'Point'; coordinates: number[] };

    @Index({ partialFilterExpression: { archived: false } })
    @IsBoolean()
    archived: boolean;
}
```

The options are the ones of the driver [`IndexDescription`](https://mongodb.github.io/node-mongodb-native/7.0/interfaces/IndexDescription.html) (`key`, `name`, `unique`, `sparse`, `partialFilterExpression`, `expireAfterSeconds`, `collation`...).
On a class, the `key` is required.

Indexes are created when the model is registered (at startup), for the model and the classes it extends. `@Relationship` also creates an index on its property.
An index that can not be created (for example the same key with different options than an existing index) throws an error, and the application does not start.

| Module option         | Does                                                                                                                 |
| --------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `autoIndex: false`    | does not create the indexes (create them with `em.createIndexs(Model)`, for example in a migration)                  |
| `syncIndexes: true`   | drops the indexes of the collection that are not declared, recreates the changed ones, then creates the missing ones |

`em.syncIndexes(Model)` synchronizes the indexes of a model on demand. `em.getIndexDescriptions(Model)` returns the declared indexes, with their names.

## Schema validation

With the `schemaValidation` option, the module sets a [`$jsonSchema` validator](https://www.mongodb.com/docs/manual/core/schema-validation/) on the
collections, generated from the validation decorators. MongoDB then rejects the invalid documents, including the writes of the native collection
and of other applications:

```ts
MongoModule.forRoot({
    uri: 'mongodb://localhost:27017/my-app',
    schemaValidation: { validationAction: 'error', validationLevel: 'strict' } // the defaults
});
```

- The types come from `@IsString()`, `@IsInt()`, `@IsNumber()`, `@IsBoolean()`, `@IsDate()`, `@IsArray()`, `@IsIn()`, `@IsEnum()`, `@ValidateNested()`,
  and `@Field()` / `@Embedded()` / `@TypeObjectId()`.
- The properties without `@IsOptional()` or `@ValidateIf()` are required. The properties that are not declared are allowed.
- `getJsonSchema(Model)` returns the generated schema, to check it or to use it yourself.

Next: [Lifecycle hooks](https://github.com/Pop-Code/nestjs-mongo/wiki/Lifecycle-hooks)
