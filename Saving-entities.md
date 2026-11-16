This page shows how to write entities: insert a new one, update all its properties with `save()`, or change some of them with `patch()`.
Both validate the entity before writing it, and run its [lifecycle hooks](https://github.com/Pop-Code/nestjs-mongo/wiki/Lifecycle-hooks).

The examples are methods of the `UserService` of [Getting started](https://github.com/Pop-Code/nestjs-mongo/wiki/Getting-started),
for the `User` model of [Models](https://github.com/Pop-Code/nestjs-mongo/wiki/Models) (an `email`, a `name` and an optional `address`).
The service receives the repository of the model:

```ts
import { Injectable } from '@nestjs/common';
import { ObjectId } from 'mongodb';
import { EntityRepository, InjectRepository } from 'nestjs-mongo';

import { Address, User } from './user.entity';

@Injectable()
export class UserService {
    // the repository of the User model, injected by the module
    constructor(@InjectRepository(User) private readonly users: EntityRepository<User>) {}
}
```

## Insert a new entity

Create an instance of the model, set its properties, and `save()` it. An entity without `_id` is inserted, and `save()` sets its `_id`:

```ts
// in UserService
async register(email: string, name: string): Promise<User> {
    const user = new User(); // createdAt is set by Entity
    user.email = email;
    user.name = name;
    await this.users.save(user); // validates, then inserts
    return user; // user._id is set now
}
```

An entity whose `_id` is set by your code is inserted too, when no document has this `_id` yet.

## Update the whole entity

To update, load the entity, change it, and `save()` it again. An entity with an `_id` is updated:

```ts
// in UserService
async move(id: ObjectId, street: string, city: string): Promise<User> {
    const user = await this.users.findOneOrFail({ _id: id });
    user.address = Object.assign(new Address(), { street, city });
    return await this.users.save(user); // writes every property, sets updatedAt
}

async forgetAddress(id: ObjectId): Promise<User> {
    const user = await this.users.findOneOrFail({ _id: id });
    user.address = undefined; // a property set to undefined is removed from the document
    return await this.users.save(user);
}
```

`save()` writes **every property** of the entity. When two requests load the same user at the same time and both save it, the second one writes back the
values it loaded, and the change of the first one is lost. To avoid it, change only some properties with `patch()`, or add a
[`@Version()`](https://github.com/Pop-Code/nestjs-mongo/wiki/Optimistic-locking) property to the model.

## Change some properties

`patch()` takes the entity and the changes. It applies the changes to the entity, validates the whole entity, and writes **only the changed properties**:

```ts
// in UserService
async rename(id: ObjectId, name: string): Promise<User> {
    const user = await this.users.findOneOrFail({ _id: id });
    return await this.users.patch(user, { name }); // writes only name (and updatedAt)
}
```

Another request that changes the address of the same user at the same time keeps its change, because `patch()` does not write the address.
A property set to `undefined` in the changes is removed from the document. When the document does not exist anymore, `patch()` throws an
`EntityNotFoundException` (`404`).

## Save several entities

```ts
// in UserService
async importUsers(rows: Array<{ email: string; name: string }>): Promise<User[]> {
    const users = rows.map((row) => Object.assign(new User(), row));
    return await this.users.insertMany(users); // new entities, inserted with one request
}
```

`insertMany()` validates each entity and inserts them all with one request to MongoDB. It accepts only new entities of one model.
`saveMany(entities)` calls `save()` for each entity, one after the other, for a mix of new and existing entities.

## Options

The second argument (the third for `patch()`) takes options:

```ts
// in UserService
await this.users.save(user, { skipHooks: true, writeConcern: { w: 'majority' } });
```

| Option             | Does                                                                                     |
| ------------------ | ---------------------------------------------------------------------------------------- |
| `skipValidation`   | writes without validating the entity                                                     |
| `validatorOptions` | the options of class-validator, for example `{ groups: ['admin'] }`                      |
| `skipHooks`        | does not run the lifecycle hooks                                                         |
| driver options     | the `InsertOneOptions` / `UpdateOptions` of the driver (`writeConcern`...)               |

## Errors

| Error                       | When                                                                                     |
| --------------------------- | ---------------------------------------------------------------------------------------- |
| `EntityValidationException` | the entity is not valid (a `400`), see [Validation](https://github.com/Pop-Code/nestjs-mongo/wiki/Validation) |
| `DuplicateKeyException`     | a value is already used in a unique index (a `409`)                                     |
| `OptimisticLockException`   | the document changed since it was loaded (a `409`), see [Optimistic locking](https://github.com/Pop-Code/nestjs-mongo/wiki/Optimistic-locking) |
| `EntityNotFoundException`   | `patch()` of a document that does not exist (a `404`)                                   |

Next: [Atomic updates](https://github.com/Pop-Code/nestjs-mongo/wiki/Atomic-updates)
