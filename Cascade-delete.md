MongoDB does not delete the documents that reference a deleted document: the reviews of a deleted product would stay, pointing to nothing.
With `cascade: [CascadeType.DELETE]` on a [relationship](https://github.com/Pop-Code/nestjs-mongo/wiki/Relationships), deleting an entity also deletes
the entities related to it.

There are two directions, depending on where the `_id` is stored.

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

A review stores the `_id` of its product, so the cascade goes from the product to its reviews. In the `ProductService` of
[Finding entities](https://github.com/Pop-Code/nestjs-mongo/wiki/Finding-entities) (`this.products` is the repository of the `Product` model):

```ts
// in ProductService
async remove(id: ObjectId): Promise<void> {
    await this.products.deleteOne({ _id: id }); // also deletes the reviews whose productId is id
}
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

A gallery stores the list of its pictures, so the cascade goes from the gallery to the pictures of the list. In a `GalleryService`:

```ts
@Injectable()
export class GalleryService {
    constructor(@InjectRepository(Gallery) private readonly galleries: EntityRepository<Gallery>) {}

    async remove(id: ObjectId): Promise<void> {
        await this.galleries.deleteOne({ _id: id }); // also deletes the pictures of its pictureIds
    }
}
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
