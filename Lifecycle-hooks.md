Decorate the methods of a model to run them when its entities are written, deleted or loaded:

```ts
import {
    AfterDelete,
    AfterInsert,
    AfterLoad,
    AfterUpdate,
    BeforeDelete,
    BeforeInsert,
    BeforeSave,
    BeforeUpdate,
    Collection,
    Entity
} from 'nestjs-mongo';

@Collection('articles')
export class Article extends Entity {
    @IsString()
    title: string;

    @IsString()
    @IsOptional()
    searchTitle?: string;

    __wordCount?: number; // runtime only: never written

    @BeforeSave() // before each insert and update
    normalize() {
        this.searchTitle = this.title.toLowerCase();
    }

    @AfterLoad()
    count() {
        this.__wordCount = this.title.split(' ').length;
    }

    @BeforeDelete()
    async archive() {
        await archiveService.store(this); // the hooks can be async (except @AfterLoad)
    }
}
```

| Decorator         | Runs                                                                                                        |
| ----------------- | ----------------------------------------------------------------------------------------------------------- |
| `@BeforeInsert()` | before `save()` inserts the entity, and before `insertMany()`                                               |
| `@AfterInsert()`  | after the insert                                                                                            |
| `@BeforeUpdate()` | before `save()` updates the entity, and before `patch()`                                                    |
| `@AfterUpdate()`  | after the update                                                                                            |
| `@BeforeSave()`   | before each insert and update (`@BeforeInsert()` + `@BeforeUpdate()`)                                       |
| `@AfterSave()`    | after each insert and update                                                                                |
| `@BeforeDelete()` | before `deleteOne()` / `deleteMany()` delete the entity (also for a soft delete and the cascades)           |
| `@AfterDelete()`  | after `deleteOne()` / `deleteMany()` / `findOneAndDelete()` delete the entity                               |
| `@AfterLoad()`    | after an entity is loaded from the database (`find`, `findOne`, `findOneAndUpdate`, `aggregate` with `as`, change streams of `EntityService.subscribe()`) |

- The before hooks run **before the validation**: they can set the properties to validate.
- `@AfterLoad()` methods must be synchronous (the cursors map their documents synchronously).
- The hooks of the parent classes run first. A class can have several methods for the same hook.
- Pass `skipHooks: true` to `save()`, `patch()`, `insertMany()`, `deleteOne()` or `deleteMany()` not to run them.
- The atomic updates (`updateOne`, `updateMany`, `upsert`, `bulkWrite`) and the native collection do not run the hooks: there is no entity.

Next: [Soft delete and versioning](https://github.com/Pop-Code/nestjs-mongo/wiki/Soft-delete-and-versioning)
