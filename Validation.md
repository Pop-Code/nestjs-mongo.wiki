The entities are validated with [class-validator](https://github.com/typestack/class-validator) before they are written.

## Validation on save

`save()`, `patch()` and `insertMany()` validate the entity first. An invalid entity is not written, and an `EntityValidationException` is thrown:

```ts
const user = Object.assign(new User(), { email: 'not an email', name: 'Ada' });
try {
    await this.users.save(user);
} catch (e) {
    if (e instanceof EntityValidationException) {
        e.getStatus(); // 400
        e.errors; // the ValidationError[] of class-validator
    }
}
```

`EntityValidationException` is a NestJS `BadRequestException`: thrown from a controller, it is a `400 Bad Request` response with the errors.

### Change the error

Set `exceptionFactory` in the [module options](https://github.com/Pop-Code/nestjs-mongo/wiki/Configuration):

```ts
MongoModule.forRoot({
    uri: 'mongodb://localhost:27017/shop',
    exceptionFactory: (errors) => new UnprocessableEntityException(errors)
});
```

### Options of a call

```ts
await this.users.save(user, { validatorOptions: { groups: ['admin'] } }); // class-validator options
await this.users.save(user, { skipValidation: true }); // write without validation
```

### Validate without saving

```ts
const errors = await this.users.validate(user); // ValidationError[]
await this.users.validate(user, {}, true); // throws the exception of exceptionFactory
```

## Unique values

`@IsUnique()` checks that no other document has the same value, and creates a unique index:

```ts
@Collection('products')
export class Product extends Entity {
    @IsString()
    @IsUnique()
    sku: string;

    // unique per shop: a compound unique index { slug: 1, shopId: 1 }
    @IsString()
    @IsUnique({ keys: ['shopId'] })
    slug: string;

    @TypeObjectId()
    shopId: ObjectId;
}
```

| Option    | Does                                                                         |
| --------- | ---------------------------------------------------------------------------- |
| `keys`    | the other properties of a compound unique key                                |
| `sparse`  | creates a sparse index, and checks a missing key as "the key does not exist" |
| `noIndex` | validates only, without creating the index                                   |

Every class-validator option is accepted too (`message`, `groups`...).

- The check ignores the entity itself, so an update does not fail on its own value.
- It counts the [soft deleted](https://github.com/Pop-Code/nestjs-mongo/wiki/Soft-delete) documents, like the index does.
- It can not prevent two concurrent saves of the same value: the index does. A write rejected by the index throws a `DuplicateKeyException` (`409 Conflict`).
  Keep the index (the default).

## Valid relationships

`@IsValidRelationship()` checks that the referenced documents exist. See [Relationships](https://github.com/Pop-Code/nestjs-mongo/wiki/Relationships#validation).

## Schema validation

The `schemaValidation` option sets a [`$jsonSchema` validator](https://www.mongodb.com/docs/manual/core/schema-validation/) on the collections,
generated from the decorators. MongoDB itself then rejects the invalid documents, including the writes of other applications and of the native collection:

```ts
MongoModule.forRoot({
    uri: 'mongodb://localhost:27017/shop',
    schemaValidation: { validationAction: 'error', validationLevel: 'strict' } // the defaults
});
```

The schema of `Product` is:

```json
{
    "bsonType": "object",
    "required": ["createdAt", "name", "price", "stock", "tags"],
    "properties": {
        "_id": { "bsonType": "objectId" },
        "name": { "bsonType": "string" },
        "price": { "bsonType": ["double", "int", "long", "decimal"] },
        "stock": { "bsonType": ["int", "long"] },
        "tags": { "bsonType": "array", "items": { "bsonType": "string" } },
        "createdAt": { "bsonType": "date" },
        "updatedAt": { "bsonType": ["date", "null"] }
    }
}
```

- The types come from `@IsString()`, `@IsInt()`, `@IsNumber()`, `@IsBoolean()`, `@IsDate()`, `@IsArray()`, `@IsIn()`, `@IsEnum()`, `@ValidateNested()`,
  `@Field()`, `@Embedded()` and `@TypeObjectId()`.
- The properties without `@IsOptional()` or `@ValidateIf()` are required. The other properties of the documents are allowed.
- `getJsonSchema(Product)` returns the schema, to check it.

Next: [Indexes](https://github.com/Pop-Code/nestjs-mongo/wiki/Indexes)
