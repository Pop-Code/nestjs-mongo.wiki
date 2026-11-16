The entities are validated with [class-validator](https://github.com/typestack/class-validator) before they are written, with the decorators of their model.
An invalid entity is never written.

## Validation on save

The `User` model of [Models](https://github.com/Pop-Code/nestjs-mongo/wiki/Models) has an `@IsEmail()` email. The examples are methods of the
`UserService` of [Saving entities](https://github.com/Pop-Code/nestjs-mongo/wiki/Saving-entities) (`this.users` is the repository of the `User` model).

`save()`, `patch()` and `insertMany()` validate the entity first. When it is invalid, they write nothing and throw an `EntityValidationException`:

```ts
// in UserService
async register(email: string, name: string): Promise<User> {
    const user = Object.assign(new User(), { email, name });
    return await this.users.save(user); // register('not an email', 'Ada') throws an EntityValidationException
}
```

`EntityValidationException` is a NestJS `BadRequestException`. You usually do not catch it: thrown from a controller, the client gets a
`400 Bad Request` response with the list of errors. When you need the errors in your code, they are in its `errors` property:

```ts
@Controller('users')
export class UserController {
    constructor(private readonly userService: UserService) {}

    @Post()
    async register(@Body() body: { email: string; name: string }) {
        try {
            return await this.userService.register(body.email, body.name);
        } catch (e) {
            if (e instanceof EntityValidationException) {
                // e.errors: the ValidationError[] of class-validator,
                // like [{ property: 'email', constraints: { isEmail: 'email must be an email' } }]
                throw new BadRequestException(e.errors.map((error) => `${error.property} is not valid`));
            }
            throw e;
        }
    }
}
```

### Change the error

To throw another error, set `exceptionFactory` in the [module options](https://github.com/Pop-Code/nestjs-mongo/wiki/Configuration). It receives the
`ValidationError[]` and returns the error to throw:

```ts
MongoModule.forRoot({
    uri: 'mongodb://localhost:27017/shop',
    exceptionFactory: (errors) => new UnprocessableEntityException(errors) // a 422 instead of a 400
});
```

### Options of a call

`save()` and `patch()` accept the validation options of one call:

```ts
// in UserService
async registerAdmin(user: User): Promise<User> {
    // validates the decorators of the 'admin' group (a class-validator option)
    return await this.users.save(user, { validatorOptions: { groups: ['admin'] } });
}

async importTrusted(user: User): Promise<User> {
    return await this.users.save(user, { skipValidation: true }); // writes without validation
}
```

### Validate without saving

`validate()` checks an entity without writing it, for example before you show a form again:

```ts
// in UserService
async check(user: User): Promise<string[]> {
    const errors = await this.users.validate(user); // ValidationError[], empty when the user is valid
    return errors.map((error) => error.property);
}
```

Pass `true` as third argument to throw the error of `exceptionFactory` instead: `await this.users.validate(user, {}, true)`.

## Unique values

`@IsUnique()` checks on save that no other document has the same value, and creates a unique index on the property.
The `User` model of [Models](https://github.com/Pop-Code/nestjs-mongo/wiki/Models) uses it for the email, and the `Product` model for the sku:

```ts
@Collection('users')
export class User extends Entity {
    @IsEmail()
    @IsUnique() // no two users with the same email
    email: string;
}
```

Saving a second user with an email already used throws an `EntityValidationException`, with the error
`An item User with similar values already exists (email)`.

A value can also be unique **within a group**. With `keys`, the check and the index use several properties. Here, a coupon code can exist once per shop:

```ts
@Collection('coupons')
export class Coupon extends Entity {
    @IsString()
    @IsUnique({ keys: ['shopId'] }) // a compound unique index { code: 1, shopId: 1 }
    code: string;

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
    "required": ["createdAt", "name", "price", "sku", "stock", "tags"],
    "properties": {
        "_id": { "bsonType": "objectId" },
        "sku": { "bsonType": "string" },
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
