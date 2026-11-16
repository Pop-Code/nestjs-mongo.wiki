Serialization turns entities into plain objects (for a response), and plain objects into entities (from a request body).

## Entity to plain object

Models extend `Entity`, which has two methods:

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

```ts
user.serialize();
// { _id: '665f…', email: 'ada@example.com', name: 'Ada', createdAt: Date }

user.toJSON(); // what JSON.stringify and the NestJS responses use
// { _id: '665f…', email: 'ada@example.com', name: 'Ada', createdAt: '2026-11-16T10:00:00.000Z', displayName: 'Ada <ada@example.com>' }
```

| Method        | Built with                                       | ObjectIds   | Dates          | Getters                    | `@Exclude()` | `@Expose()` |
| ------------- | ------------------------------------------------ | ----------- | -------------- | -------------------------- | ------------ | ----------- |
| `serialize()` | class-transformer `instanceToPlain()`            | hex strings | `Date`         | with `@Expose()` only      | applied      | applied     |
| `toJSON()`    | the own properties and the getters of the class  | hex strings | ISO strings    | the getters of the class   | applied      | not applied |

Both remove the properties that start with `__`. Returning an entity from a controller uses `toJSON()`.

## Plain object to entity

`fromPlain()` creates an entity from a plain object, for example a request body:

```ts
const user = this.users.fromPlain({ email: 'ada@example.com', name: 'Ada' }); // a User instance
```

The values are converted with the decorators of the model (see [Embedded documents and types](https://github.com/Pop-Code/nestjs-mongo/wiki/Embedded-documents-and-types)):
an `ObjectId` hex string of a relationship becomes an `ObjectId`, a sub object of an `@Embedded` property becomes an instance...
The properties that start with `__`, and the `__proto__`, `constructor` and `prototype` keys, are ignored.

To use class-transformer options (`groups`, `excludeExtraneousValues`...), pass them: `fromPlain(body, { groups: ['admin'] })` creates the instance with
class-transformer's `plainToInstance()`.

## Merge into an entity

`merge()` copies data into an existing entity:

```ts
const user = await this.users.findOneOrFail({ _id: id });
this.users.merge(user, { name: 'Ada L.', address: { city: 'London' } });
// name is replaced, address.city is replaced, address.street is kept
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

`@Slugify` fills an empty property with a slug (with [slugify](https://github.com/simov/slugify)) when an entity is created with `fromPlain()`:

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
this.products.fromPlain({ name: 'Summer T-shirt' }).slug; // 'summer-t-shirt'
```

| Option     | Does                                                                         |
| ---------- | ---------------------------------------------------------------------------- |
| `keys`     | the properties of the slug, in order                                         |
| `generate` | a function that returns the text of the slug, instead of `keys`              |
| `options`  | the options of slugify (`lower`, `strict`, `replacement`...)                 |
| `expose`   | adds `@Expose()`: needed to create the slug when the data has no `slug` key |

An existing value is kept.

Next: [Errors](https://github.com/Pop-Code/nestjs-mongo/wiki/Errors)
