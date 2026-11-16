Serialization turns entities into plain objects (for a response), and plain objects into entities (from a request body).

The examples use the `UserService` of [Getting started](https://github.com/Pop-Code/nestjs-mongo/wiki/Getting-started)
(`this.users` is the repository of the `User` model, and `get(id)` returns a user or throws a `404`), and a `UserController` that calls it.

## Entity to plain object

To answer a request, a controller returns entities. The `User` model below has a `passwordHash` that must never leave the server,
and a `displayName` getter computed from the other properties:

```ts
@Collection('users')
export class User extends Entity {
    @IsEmail()
    email: string;

    @IsString()
    name: string;

    @Exclude({ toPlainOnly: true }) // never in the output
    @IsString()
    passwordHash: string;

    get displayName() {
        return `${this.name} <${this.email}>`;
    }
}
```

Every entity has two methods to turn it into a plain object, `serialize()` and `toJSON()`:

```ts
@Controller('users')
export class UserController {
    constructor(private readonly userService: UserService) {}

    @Get(':id')
    async get(@Param('id', ObjectIdPipe) id: ObjectId) {
        const user = await this.userService.get(id);

        return user; // NestJS calls user.toJSON():
        // { _id: '665f…', email: 'ada@example.com', name: 'Ada', createdAt: '2026-11-16T10:00:00.000Z', displayName: 'Ada <ada@example.com>' }

        // or return user.serialize(), built with class-transformer:
        // { _id: '665f…', email: 'ada@example.com', name: 'Ada', createdAt: Date }
    }
}
```

In both, `passwordHash` is removed by its `@Exclude()`. They differ on the getters and on the class-transformer features:

| Method        | Built with                                       | ObjectIds   | Dates          | Getters                    | `@Exclude()` | `@Expose()` |
| ------------- | ------------------------------------------------ | ----------- | -------------- | -------------------------- | ------------ | ----------- |
| `serialize()` | class-transformer `instanceToPlain()`            | hex strings | `Date`         | with `@Expose()` only      | applied      | applied     |
| `toJSON()`    | the own properties and the getters of the class  | hex strings | ISO strings    | the getters of the class   | applied      | not applied |

Both remove the properties that start with `__`. Returning an entity from a controller uses `toJSON()`.

## Plain object to entity

A request body is a plain object: its dates and ids are strings, and it has no methods. `fromPlain()` creates an instance of the model from it:

```ts
// in UserService
async registerFrom(body: { email: string; name: string; address?: { street: string; city: string } }): Promise<User> {
    const user = this.users.fromPlain(body); // a User instance, body.address becomes an Address instance
    return await this.users.save(user);
}
```

The values are converted with the decorators of the model (see [Embedded documents and types](https://github.com/Pop-Code/nestjs-mongo/wiki/Embedded-documents-and-types)):
an `ObjectId` hex string of a relationship becomes an `ObjectId`, a sub object of an `@Embedded` property becomes an instance...
The properties that start with `__`, and the `__proto__`, `constructor` and `prototype` keys, are ignored.

To use class-transformer options (`groups`, `excludeExtraneousValues`...), pass them: `fromPlain(body, { groups: ['admin'] })` creates the instance with
class-transformer's `plainToInstance()`.

## Merge into an entity

`merge()` copies a part of a request body (a partial update) into an entity you loaded. Sub objects are merged, so the client can send only
the properties it changes:

```ts
// in UserService
async update(id: ObjectId, changes: Partial<User>): Promise<User> {
    const user = await this.users.findOneOrFail({ _id: id }); // { name: 'Ada', address: { street: '1 main street', city: 'Paris' } }
    this.users.merge(user, changes); // changes: { name: 'Ada L.', address: { city: 'London' } }
    // user: { name: 'Ada L.', address: { street: '1 main street', city: 'London' } }
    return await this.users.save(user);
}
```

| Value of the data   | In the entity                                           |
| ------------------- | ------------------------------------------------------- |
| a sub object        | merged: its other properties are kept                   |
| an array            | replaces the array                                      |
| `null`              | sets `null`                                             |
| `undefined`         | ignored                                                 |
| any other value     | replaces the value                                      |

`merge()` does not save: call `save()` or `patch()` after it. It is what `EntityService.update()` uses.

## Slugs

A slug is the readable part of a url (`/products/summer-t-shirt`). `@Slugify` creates it from other properties
(with [slugify](https://github.com/simov/slugify)) when an entity is created with `fromPlain()` and has no slug yet:

```ts
@Collection('products')
export class Product extends Entity {
    @IsString()
    name: string;

    @Slugify<Product>({ keys: ['name'], expose: true, options: { lower: true, strict: true } })
    @IsString()
    slug: string;
}
```

```ts
// in ProductService (this.products is the repository of the Product model)
async create(body: { name: string; price: number }): Promise<Product> {
    const product = this.products.fromPlain(body); // product.slug is 'summer-t-shirt' for the name 'Summer T-shirt'
    return await this.products.save(product);
}
```

| Option     | Does                                                                         |
| ---------- | ---------------------------------------------------------------------------- |
| `keys`     | the properties of the slug, in order                                         |
| `generate` | a function that returns the text of the slug, instead of `keys`              |
| `options`  | the options of slugify (`lower`, `strict`, `replacement`...)                 |
| `expose`   | adds `@Expose()`: needed to create the slug when the data has no `slug` key |

An existing value is kept.

Next: [Errors](https://github.com/Pop-Code/nestjs-mongo/wiki/Errors)
