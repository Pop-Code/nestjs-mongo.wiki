Decorate the methods of a model to run them when its entities are written, deleted or loaded.
A hook is a method of the entity: it works with the entity itself (its own properties).

## Example

This `User` lowercases its email and hashes its password before it is saved, and remembers its email when it is loaded:

```ts
import { randomBytes, scrypt } from 'node:crypto';
import { promisify } from 'node:util';

import { IsEmail, IsString } from 'class-validator';
import { AfterLoad, BeforeSave, Collection, Entity } from 'nestjs-mongo';

const hash = async (password: string) => {
    const salt = randomBytes(16).toString('hex');
    const key = (await promisify(scrypt)(password, salt, 64)) as Buffer;
    return `${salt}:${key.toString('hex')}`;
};

@Collection('users')
export class User extends Entity {
    @IsEmail()
    email: string;

    @IsString()
    passwordHash: string;

    __password?: string; // set by the application, never written
    __loadedEmail?: string; // runtime only

    @BeforeSave() // before each insert and update, before the validation
    normalize() {
        this.email = this.email.toLowerCase();
    }

    @BeforeSave()
    async hashPassword() {
        // the hooks can be async (except @AfterLoad)
        if (this.__password !== undefined) {
            this.passwordHash = await hash(this.__password);
            this.__password = undefined;
        }
    }

    @AfterLoad()
    remember() {
        this.__loadedEmail = this.email;
    }

    get emailChanged() {
        return this.__loadedEmail !== undefined && this.__loadedEmail !== this.email;
    }
}
```

The hooks run by themselves when the entity is saved or loaded. In the `UserService` of [Getting started](https://github.com/Pop-Code/nestjs-mongo/wiki/Getting-started)
(`this.users` is the repository of the `User` model), registering a user only sets its properties:

```ts
// in UserService
async register(email: string, password: string): Promise<User> {
    const user = Object.assign(new User(), { email, __password: password });
    // save() runs normalize() and hashPassword(), then validates and inserts the user
    return await this.users.save(user); // register('Ada@Example.com', 'secret'): email 'ada@example.com', passwordHash set
}
```

## The hooks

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

## Rules

- The before hooks run **before the validation**: they can set the properties to validate.
- `@AfterLoad()` methods must be synchronous (the cursors map their documents synchronously).
- The hooks of the parent classes run first. A class can have several methods for the same hook.
- Pass `skipHooks: true` to `save()`, `patch()`, `insertMany()`, `deleteOne()`, `deleteMany()` or `findOneAndDelete()` not to run them.
- The atomic updates (`updateOne`, `updateMany`, `upsert`, `bulkWrite`) and the native collection do not run the hooks: there is no entity.

## Side effects with services

The entities are not created by the NestJS dependency injection: a hook can not use a provider (a mailer, an audit log, a queue...).
Do these side effects in your services, around the operations of the repository:

```ts
@Injectable()
export class UserService {
    constructor(
        @InjectRepository(User) private readonly users: EntityRepository<User>,
        private readonly mailer: MailerService
    ) {}

    async delete(id: ObjectId) {
        const user = await this.users.findOneOrFail({ _id: id });
        await this.users.deleteOne({ _id: user._id });
        await this.mailer.sendGoodbye(user.email); // after the delete succeeded
    }
}
```

Keep these side effects out of a transaction function: the driver may run it more than once, and it can still be aborted.
To react to the changes of a collection whatever made them, use a [change stream](https://github.com/Pop-Code/nestjs-mongo/wiki/Change-streams).

Next: [Transactions](https://github.com/Pop-Code/nestjs-mongo/wiki/Transactions)
