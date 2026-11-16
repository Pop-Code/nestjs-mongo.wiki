With `cascade: [CascadeType.DELETE]`, deleting an entity also deletes the entities related to it.

## From the parent to the children

On a single relationship, deleting the **referenced** entity deletes the entities that reference it:

```ts
@Collection('reviews')
export class Review extends Entity {
    // deleting a Product deletes its reviews
    @Relationship({ type: () => Product, cascade: [CascadeType.DELETE] })
    @IsValidRelationship()
    productId: ObjectId;
}
```

```ts
await this.products.deleteOne({ _id: tshirt._id }); // also deletes the reviews whose productId is the t-shirt
```

## From the owner to the list

On an `isArray` relationship, deleting the entity that **holds the list** deletes the entities of the list:

```ts
@Collection('galleries')
export class Gallery extends Entity {
    // deleting a Gallery deletes its pictures
    @Relationship({ type: () => Picture, isArray: true, cascade: [CascadeType.DELETE] })
    pictureIds: ObjectId[] = [];
}
```

```ts
await this.galleries.deleteOne({ _id: gallery._id }); // also deletes the pictures of pictureIds
```

## Rules

- Cascades are recursive: deleting a product deletes its reviews, which delete their own cascades.
- The model that declares the relationship (`Review`, `Gallery`) must be registered with `forFeature()`: the cascades are set up when it is registered.
- The related entities are deleted with `deleteMany()`: their [hooks](https://github.com/Pop-Code/nestjs-mongo/wiki/Lifecycle-hooks) run, and the models with a
  `@DeletedAt()` property are [soft deleted](https://github.com/Pop-Code/nestjs-mongo/wiki/Soft-delete) (unless the delete has `hard: true`).
- Cascades run with `deleteOne()`, `deleteMany()` and `findOneAndDelete()` of the repositories and the manager, not with the native collection.
- A cascade writes in several collections: run the delete in a [transaction](https://github.com/Pop-Code/nestjs-mongo/wiki/Transactions) to make it atomic.
- A [dynamic relationship](https://github.com/Pop-Code/nestjs-mongo/wiki/Relationships#dynamic-types) needs `possibleTypes`, so a cascade is set up for each model.

Next: [Lifecycle hooks](https://github.com/Pop-Code/nestjs-mongo/wiki/Lifecycle-hooks)
