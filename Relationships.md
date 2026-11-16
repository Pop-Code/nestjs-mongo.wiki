A relationship is a property that holds the `_id` of another entity (or a list of `_id`). MongoDB has no foreign keys:
the module validates the references, loads them, and deletes them in cascade.

## Declare a relationship

```ts
import { ObjectId } from 'mongodb';
import { Collection, Entity, IsValidRelationship, Relationship } from 'nestjs-mongo';

@Collection('orders')
export class Order extends Entity {
    @Relationship(() => User) // one user
    @IsValidRelationship()
    userId: ObjectId;

    @Relationship({ type: () => Product, isArray: true }) // a list of products
    @IsValidRelationship()
    productIds: ObjectId[] = [];

    @Relationship(() => Coupon)
    @IsValidRelationship()
    @IsOptional() // an optional relationship
    couponId?: ObjectId;
}
```

`@Relationship`:

- converts the value to `ObjectId` (a hex string from a request body becomes an `ObjectId`),
- creates an index on the property (named `<Class>_<property>_relationship`),
- tells the module the related model, for the validation, the loading and the cascades.

## The related model

| Form                           | When                                                                                                   |
| ------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `() => User`                   | the usual form (the function avoids the problems of circular imports)                                  |
| `'User'`                       | the name of a registered model, when even a function causes circular imports                          |
| `(entity) => User` or `false`  | a [dynamic type](#dynamic-types): the model depends on the entity                                      |

## Options

| Option          | Does                                                                                                          |
| --------------- | ------------------------------------------------------------------------------------------------------------- |
| `type`          | the related model (the forms above)                                                                           |
| `isArray`       | the property holds a list of `_id`                                                                            |
| `cascade`       | `[CascadeType.DELETE]`: see [Cascade delete](https://github.com/Pop-Code/nestjs-mongo/wiki/Cascade-delete)    |
| `index`         | `{ description }` changes the index (`unique`, a compound `key`...)                                          |
| `possibleTypes` | the values of a dynamic type, see [Dynamic types](#dynamic-types)                                             |

## Validation

`@IsValidRelationship()` checks on save that the referenced documents exist:

```ts
const order = Object.assign(new Order(), { userId: new ObjectId(), productIds: [] });
await this.orders.save(order); // EntityValidationException, error: "The property userId contains an invalid relationship"
```

For a list, the ids are checked with one query, and the error gives the index of each invalid id.

Add your own rule with `with`: an async function that receives the entity and the loaded relationship, and returns `true` or an error message:

```ts
@Relationship({ type: () => Product, isArray: true })
@IsValidRelationship({
    with: async (order: Order, products: Product[]) =>
        products.every((product) => product.stock > 0) ? true : 'A product is out of stock'
})
productIds: ObjectId[] = [];
```

## Dynamic types

When a property can reference several models, return the model from the entity, and list the possible values of the property that decides it:

```ts
export enum ReviewTarget {
    Product = 'Product',
    Shop = 'Shop'
}

@Collection('reviews')
export class Review extends Entity {
    @IsEnum(ReviewTarget)
    targetType: ReviewTarget;

    @Relationship<Product | Shop>({
        type: (review: Review) =>
            review.targetType === ReviewTarget.Product ? Product : review.targetType === ReviewTarget.Shop ? Shop : false,
        possibleTypes: { property: 'targetType', values: Object.values(ReviewTarget) }
    })
    @IsValidRelationship()
    targetId: ObjectId;
}
```

Return `false` when the model can not be decided: loading the relationship then throws an error. `possibleTypes` is needed for the cascades.

Next: [Loading relationships](https://github.com/Pop-Code/nestjs-mongo/wiki/Loading-relationships)
