## From plain objects

`fromPlain()` (on the manager or a repository) builds a model instance, for example from a request body, with the
[loading decorators](https://github.com/Pop-Code/nestjs-mongo/wiki/Entities-and-repositories#loading-documents) of the model:

```ts
const user = this.users.fromPlain(body); // a User instance, ObjectId strings become ObjectId
```

Pass class-transformer options (`fromPlain(body, { groups: ['admin'] })`) to build the instance with class-transformer's `plainToInstance()` instead.

`merge(entity, data)` merges data into an existing entity: the sub objects are merged (their other properties are kept), the arrays and the
other values replace the values of the entity (`null` included), and the `undefined` values of `data` are ignored. It is what `EntityService.update()` uses.

Properties starting with `__`, and the `__proto__`, `constructor` and `prototype` keys, are excluded from the transformations: use the `__` prefix for runtime-only state.

## To plain objects

Models extend `Entity`, which is `@Serializable()`. It adds two methods:

| Method        | Returns                                                                                                                                                            |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `serialize()` | a plain object built with class-transformer (`instanceToPlain`): `@Exclude()` / `@Expose()` apply, ObjectIds become hex strings                                    |
| `toJSON()`    | the own properties and the getters, without the `__` properties and the `@Exclude()` properties and getters. `JSON.stringify` (and so NestJS responses) uses it |

```ts
@Collection('users')
export class User extends Entity {
    @IsString()
    firstName: string;

    @IsString()
    lastName: string;

    @Exclude({ toPlainOnly: true })
    @IsString()
    passwordHash: string;

    get fullName() {
        return `${this.firstName} ${this.lastName}`;
    }
}

@Get(':id')
async get(@Param('id', RequiredRelationshipPipe) user: User) {
    return user.serialize(); // no passwordHash, _id as a string
}
```

Returning the entity itself (`return user;`) goes through `toJSON()`: `passwordHash` is not in the response either, but the ObjectIds are not converted by class-transformer.

`@Serializable()` works on any class (`Filter` and `PaginatedData` use it too).

## ObjectId properties

Use `@TypeObjectId()` for an `ObjectId` property that is not a relationship (`@Relationship` already does it), and `@TypeObjectId(true)` for an array:

```ts
@TypeObjectId()
ownerId: ObjectId;

@TypeObjectId(true)
viewerIds: ObjectId[];
```

The value becomes an `ObjectId` in `fromPlain()` and a hex string in `serialize()`.

## Slugs

`@Slugify` fills an empty property with a slug (with [slugify](https://github.com/simov/slugify)) when an instance is created with `fromPlain()`:

```ts
@Collection('articles')
export class Article extends Entity {
    @IsString()
    title: string;

    @Slugify<Article>({ keys: ['title'], options: { lower: true, strict: true } })
    @IsString()
    slug: string;

    // or with a function
    @Slugify<Article>({ generate: (article) => `${article.title} ${article.createdAt.getFullYear()}` })
    @IsString()
    slugWithYear: string;
}
```

An existing value is kept. `expose: true` adds `@Expose()` to the property.

Next: [Change streams](https://github.com/Pop-Code/nestjs-mongo/wiki/Change-streams)
