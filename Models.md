A model is a class that describes the documents of a collection. Its instances are called entities.

## The models of the guides

The guides use these three models. Each decorator is explained in its own page.

```ts
import { IsEmail, IsIn, IsInt, IsNumber, IsOptional, IsString, Min, ValidateNested } from 'class-validator';
import { ObjectId } from 'mongodb';
import { Collection, Embedded, Entity, IsUnique, IsValidRelationship, Relationship } from 'nestjs-mongo';

export class Address {
    @IsString()
    street: string;

    @IsString()
    city: string;
}

@Collection('users')
export class User extends Entity {
    @IsEmail()
    @IsUnique()
    email: string;

    @IsString()
    name: string;

    @ValidateNested()
    @Embedded(() => Address)
    @IsOptional()
    address?: Address;
}

@Collection('products')
export class Product extends Entity {
    @IsString()
    @IsUnique()
    sku: string; // the product reference, like 'TSHIRT-01'

    @IsString()
    name: string;

    @IsNumber()
    @Min(0)
    price: number;

    @IsInt()
    @Min(0)
    stock = 0;

    @IsString({ each: true })
    tags: string[] = [];
}

@Collection('orders')
export class Order extends Entity {
    @Relationship(() => User)
    @IsValidRelationship()
    userId: ObjectId;

    @Relationship({ type: () => Product, isArray: true })
    @IsValidRelationship()
    productIds: ObjectId[] = [];

    @IsNumber()
    total = 0;

    @IsIn(['pending', 'paid', 'shipped'])
    status = 'pending';
}
```

| Decorator                 | Page                                                                                              |
| ------------------------- | ------------------------------------------------------------------------------------------------- |
| `@Collection`, `Entity`   | this page                                                                                         |
| `@Embedded`               | [Embedded documents and types](https://github.com/Pop-Code/nestjs-mongo/wiki/Embedded-documents-and-types) |
| class-validator, `@IsUnique` | [Validation](https://github.com/Pop-Code/nestjs-mongo/wiki/Validation)                         |
| `@Relationship`, `@IsValidRelationship` | [Relationships](https://github.com/Pop-Code/nestjs-mongo/wiki/Relationships)        |

## Rules

**`@Collection(name)` is required.** It gives the name of the collection.

**`Entity` adds three properties**:

| Property    | Type       | Set                                    |
| ----------- | ---------- | -------------------------------------- |
| `_id`       | `ObjectId` | on insert                              |
| `createdAt` | `Date`     | when the instance is created           |
| `updatedAt` | `Date`     | on every update                        |

**Every stored property needs a class-validator decorator.** The entities are validated with `whitelist: true`: a property without any
class-validator decorator is not written (it stays on the entity). Use `@Allow()` for a property without rules.

**Default values** (`stock = 0`) are set on the new instances, and on the documents that do not have the property when they are loaded.

**Properties that start with `__` are never written nor loaded.** Use the prefix for runtime state:

```ts
export class User extends Entity {
    __cartCount?: number; // computed by the application, never stored
}
```

**Models can extend other models.** The validation, the indexes, the relationships and the hooks of the parent class are inherited:

```ts
@Collection('admins')
export class Admin extends User {
    @IsString({ each: true })
    permissions: string[] = [];
}
```

Next: [Embedded documents and types](https://github.com/Pop-Code/nestjs-mongo/wiki/Embedded-documents-and-types)
