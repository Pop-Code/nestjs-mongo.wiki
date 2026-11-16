## Models

```ts
import { IsInt, IsOptional, IsString, Min, ValidateNested } from 'class-validator';
import { Collection, Embedded, Entity, Field } from 'nestjs-mongo';

export class Address {
    @IsString()
    city: string;

    @IsString()
    @IsOptional()
    zip?: string;
}

@Collection('customers')
export class Customer extends Entity {
    @IsString()
    name: string;

    @IsInt()
    @Min(0)
    points = 0; // default value for new instances

    @ValidateNested()
    @Embedded(() => Address) // loaded as an Address instance
    @IsOptional()
    address?: Address;

    @ValidateNested({ each: true })
    @Embedded(() => Address, { isArray: true })
    @IsOptional()
    previousAddresses?: Address[];

    @Field(() => Date)
    @IsOptional()
    lastVisitAt?: Date;
}
```

- `@Collection(name)` is required. Classes can extend other models: decorators (validation, indexes, relationships, hooks) are inherited.
- `Entity` provides `_id: ObjectId`, `createdAt: Date` (set when the instance is created) and `updatedAt?: Date` (set on every update).
- Properties are validated with class-validator on save, with `whitelist: true`: **a property without any class-validator decorator is not written**
  (it stays on the entity). Use `@Allow()` when a property has no rule.

### Loading documents

The documents read from mongo are loaded as instances of the model:

- `ObjectId`, `Date` and the other BSON values of the documents are kept as they are,
- `@Embedded(() => Class)` loads a sub document (or an array of sub documents with `isArray: true`) as an instance of the class,
- `@Field(() => Type)` converts a value to `Date`, `String`, `Number`, `Boolean` or a class (this also converts the strings of a request body with `fromPlain()`),
- `@TypeObjectId()` converts the values of an `ObjectId` property (see [Serialization](https://github.com/Pop-Code/nestjs-mongo/wiki/Serialization#objectid-properties)),
- the class-transformer `@Type()`, `@Transform()`, `@Exclude()` and `@Expose()` decorators are supported too,
- the properties that start with `__` are never loaded nor written: use the prefix for runtime-only state.

## The entity manager

There is one `EntityManager` per connection. Repositories delegate to it, and you can inject it to work with several models:

```ts
import { EntityManager, InjectEntityManager } from 'nestjs-mongo';

constructor(@InjectEntityManager() private readonly em: EntityManager) {}

const customer = await this.em.findOne(Customer, { name: 'Ada' });
const cursor = await this.em.find(Customer, { points: { $gt: 10 } }, { limit: 20 });
const count = await this.em.count(Customer, {});
```

Queries and options are the ones of the mongodb driver (`Filter`, `FindOptions`, `CountDocumentsOptions`...), typed with the model.
`find()` returns the native `FindCursor`, mapped to model instances. See [Queries and updates](https://github.com/Pop-Code/nestjs-mongo/wiki/Queries-and-updates)
for all the methods.

## Saving

`save()` inserts an entity without `_id`, and writes every property of an entity with an `_id`:

```ts
const customer = this.em.fromPlain(Customer, { name: 'Ada' });
await this.em.save(customer); // insertOne, customer._id is now set

customer.points = 42;
customer.address = undefined; // explicitly undefined: removed with $unset
await this.em.save(customer); // updateOne({ _id }, { $set, $unset }), updatedAt is set
```

- The [lifecycle hooks](https://github.com/Pop-Code/nestjs-mongo/wiki/Lifecycle-hooks) run, then the entity is validated. When it is invalid,
  `save()` throws the result of the `exceptionFactory` of the module options (by default an `EntityValidationException`, a `400 Bad Request`).
- An entity with an `_id` set by your code is inserted when the document does not exist.
- A write on a unique index throws a `DuplicateKeyException` (a `409 Conflict`).
- Options: every `InsertOneOptions` / `UpdateOptions` of the driver, plus `skipValidation`, `validatorOptions` (class-validator options, for example `{ groups: ['admin'] }`) and `skipHooks`.
- `saveMany(entities)` saves the entities one after the other. `insertMany(entities)` inserts new entities of one model with a single `insertMany`.

### Changing some properties

An update with `save()` writes the whole entity: two requests that change different properties of the same document overwrite each other.
To write only some properties, use `patch()`: it applies the changes to the entity, validates the whole entity, and writes only the changed properties:

```ts
await this.em.patch(customer, { points: 50, address: undefined }); // $set points, $unset address
```

`patch()` throws an `EntityNotFoundException` when the document does not exist. To change values atomically (`$inc`, `$push`...), use
[`updateOne()`](https://github.com/Pop-Code/nestjs-mongo/wiki/Queries-and-updates#updates). To detect concurrent changes, add a
[`@Version()`](https://github.com/Pop-Code/nestjs-mongo/wiki/Soft-delete-and-versioning#optimistic-locking) property.

## Deleting

```ts
await this.em.deleteOne(Customer, { _id: id }); // { deletedCount: 0 } if nothing matches
await this.em.deleteMany(Customer, { points: 0 });
const deleted = await this.em.findOneAndDelete(Customer, { name: 'Ada' }); // the deleted entity, or undefined
```

They run the delete cascades of [relationships](https://github.com/Pop-Code/nestjs-mongo/wiki/Relationships#cascade-delete) and the delete
[hooks](https://github.com/Pop-Code/nestjs-mongo/wiki/Lifecycle-hooks). `deleteOne()` and `deleteMany()` load the matching entities first to do that.
A model with a `@DeletedAt()` property is [soft deleted](https://github.com/Pop-Code/nestjs-mongo/wiki/Soft-delete-and-versioning#soft-delete).

## Repositories

Each model registered with `forFeature()` gets an `EntityRepository`, which has the methods of the manager without the model argument
(`save`, `patch`, `find`, `findById`, `paginate`, `updateOne`, `deleteOne`, `populate`...).

```ts
constructor(@InjectEntityRepository(Customer) private readonly customers: EntityRepository<Customer>) {}
// or, the same decorator
constructor(@InjectRepository(Customer) private readonly customers: EntityRepository<Customer>) {}
```

### Custom repositories

Extend `EntityRepository` to keep your queries in one place, and register it with the model:

```ts
import { EntityRepository } from 'nestjs-mongo';

export class CustomerRepository extends EntityRepository<Customer> {
    async findTop(limit = 10) {
        const cursor = await this.find({}, { sort: { points: -1 }, limit });
        return await cursor.toArray();
    }
}

@Module({
    imports: [MongoModule.forFeature({ models: [{ model: Customer, repository: CustomerRepository }] })]
})
export class CustomerModule {}

// inject it with the model as token, and your class as type
constructor(@InjectEntityRepository(Customer) private readonly customers: CustomerRepository) {}
```

## EntityService, Filter and pagination

`EntityService` is an optional base class for CRUD services. Set its `repository` and you get `create`, `get`, `list`, `update`, `delete` and `subscribe`:

```ts
import { Injectable } from '@nestjs/common';
import { EntityService, InjectEntityRepository } from 'nestjs-mongo';

@Injectable()
export class CustomerService extends EntityService<Customer, CustomerRepository> {
    constructor(@InjectEntityRepository(Customer) protected readonly repository: CustomerRepository) {
        super();
    }
}
```

| Method                       | Does                                                                                                   |
| ---------------------------- | ------------------------------------------------------------------------------------------------------ |
| `create(data, save?)`        | `fromPlain(data)`, then saves it if `save` is true                                                     |
| `get(id)`                    | `findOne({ _id })`, throws `NotFoundException`                                                         |
| `list(filter, ResponseType)` | `paginate()` with the filter, returns `{ count, data }` as an instance of `ResponseType`              |
| `update(id, data, save?)`    | `get(id)`, merges `data`, then writes only the properties of `data` with `patch()` if `save` is true |
| `delete(id)`                 | `deleteOne({ _id })`, throws `NotFoundException`                                                       |
| `subscribe(callback)`        | see [Change streams](https://github.com/Pop-Code/nestjs-mongo/wiki/Change-streams)                    |

`Filter` describes a page: `skip` (default 0), `limit` (default 50, max 500) and `orderBy` (`['property:asc' | 'property:desc']`, default `['_id:asc']`).
It is validated and transformed like any other class, so it works with the NestJS `ValidationPipe` on query strings (`?skip=0&limit=10&orderBy=name:asc,createdAt:desc`).
Override `toQuery()` to add your own criteria:

```ts
import { Type } from 'class-transformer';
import { IsInt, IsOptional } from 'class-validator';
import { Filter, PaginatedData } from 'nestjs-mongo';

export class CustomerFilter extends Filter {
    @IsInt()
    @IsOptional()
    @Type(() => Number)
    minPoints?: number;

    toQuery() {
        return this.minPoints !== undefined ? { points: { $gte: this.minPoints } } : {};
    }
}

export class CustomerPage extends PaginatedData<Customer> {}

@Get()
async list(@Query(new ValidationPipe({ transform: true })) filter: CustomerFilter) {
    return await this.customerService.list(filter, CustomerPage); // { count, data }
}
```

## Pipes

| Pipe                       | Transforms a route parameter to                                                     |
| -------------------------- | ----------------------------------------------------------------------------------- |
| `ObjectIdPipe`             | an `ObjectId` (`400 Bad Request` if malformed)                                      |
| `RelationshipPipe`         | the entity whose class is the parameter type, or `undefined`                        |
| `RequiredRelationshipPipe` | the entity whose class is the parameter type (`404 Not Found` if it does not exist) |

The relationship pipes query the connection of the model.

```ts
@Get(':id')
async get(@Param('id', RequiredRelationshipPipe) customer: Customer) {
    return customer.serialize();
}

@Delete(':id')
async remove(@Param('id', ObjectIdPipe) id: ObjectId) {
    await this.customerService.delete(id);
}
```

## Exceptions

The errors of the module are NestJS HTTP exceptions, so a controller returns the right status without a filter:

| Exception                   | Status | Thrown by                                                                                         |
| --------------------------- | ------ | ------------------------------------------------------------------------------------------------- |
| `EntityValidationException` | 400    | the default `exceptionFactory` (`errors` holds the `ValidationError[]`)                           |
| `EntityNotFoundException`   | 404    | `findOneOrFail()`, `patch()`                                                                      |
| `DuplicateKeyException`     | 409    | the writes on a unique index (`keyValue` holds the duplicate key)                                 |
| `OptimisticLockException`   | 409    | `save()` / `patch()` of a [`@Version()`](https://github.com/Pop-Code/nestjs-mongo/wiki/Soft-delete-and-versioning#optimistic-locking) model changed since it was loaded |

Next: [Queries and updates](https://github.com/Pop-Code/nestjs-mongo/wiki/Queries-and-updates)
