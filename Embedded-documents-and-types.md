The documents read from MongoDB are loaded as instances of their model. This page explains how the values of the properties are loaded.

## What is kept as it is

The values of a document keep their type: an `ObjectId` stays an `ObjectId`, a `Date` stays a `Date`, an array stays an array.
Plain sub objects stay plain objects (copied, so changing them does not change the document).

## Embedded documents

Use `@Embedded()` to load a sub document as an instance of a class, with its methods and getters:

```ts
export class Address {
    @IsString()
    street: string;

    @IsString()
    city: string;

    get label() {
        return `${this.street}, ${this.city}`;
    }
}

@Collection('users')
export class User extends Entity {
    @ValidateNested() // validate the address with the user
    @Embedded(() => Address)
    @IsOptional()
    address?: Address;

    @ValidateNested({ each: true })
    @Embedded(() => Address, { isArray: true }) // an array of embedded documents
    @IsOptional()
    previousAddresses?: Address[];
}
```

When a user is loaded, its `address` is an `Address` instance, so its getter works. In the `UserService` of
[Saving entities](https://github.com/Pop-Code/nestjs-mongo/wiki/Saving-entities) (`this.users` is the repository of the `User` model):

```ts
// in UserService
async shippingLabel(id: ObjectId): Promise<string | undefined> {
    const user = await this.users.findOneOrFail({ _id: id });
    return user.address?.label; // '1 main street, Paris'
}
```

The embedded documents are saved as plain sub documents. Add `@ValidateNested()` to validate them: without it, their decorators are not checked.

## Converting values

`@Field(() => Type)` converts the value of a property when an entity is loaded, and when it is created from a plain object with
[`fromPlain()`](https://github.com/Pop-Code/nestjs-mongo/wiki/Serialization) (a request body, where everything is a string):

```ts
@Collection('products')
export class Product extends Entity {
    @Field(() => Date)
    @IsDate()
    @IsOptional()
    availableAt?: Date; // '2026-12-01' becomes a Date

    @Field(() => Number)
    @IsNumber()
    price: number; // '12.5' becomes 12.5
}
```

| Type                         | Converts                                     |
| ---------------------------- | -------------------------------------------- |
| `Date`                       | a string or a number to a `Date`             |
| `String`, `Number`, `Boolean` | the value with `String()`, `Number()`, `Boolean()` |
| a class                      | a plain object to an instance (like `@Embedded`) |

`@Field({ type: () => Date, isArray: true })` converts each item of an array.

## ObjectId properties

Use `@TypeObjectId()` for an `ObjectId` property that is not a [relationship](https://github.com/Pop-Code/nestjs-mongo/wiki/Relationships)
(`@Relationship` already does it), and `@TypeObjectId(true)` for an array:

```ts
@TypeObjectId()
createdBy: ObjectId; // a hex string becomes an ObjectId

@TypeObjectId(true)
viewerIds: ObjectId[];
```

The values become `ObjectId` instances when they are loaded or created with `fromPlain()`, and hex strings in
[`serialize()`](https://github.com/Pop-Code/nestjs-mongo/wiki/Serialization).

## class-transformer decorators

The class-transformer decorators of your models are applied too: `@Type()`, `@Transform()`, `@Exclude()` and `@Expose()`.
`@Type(() => Address)` works like `@Embedded(() => Address)`.

Next: [Validation](https://github.com/Pop-Code/nestjs-mongo/wiki/Validation)
