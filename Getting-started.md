## Connect

Register the connection once, in your root module, with its `uri` and any
[`MongoClientOptions`](https://mongodb.github.io/node-mongodb-native/7.0/interfaces/MongoClientOptions.html) of the driver:

```ts
// app.module.ts
import { Module } from '@nestjs/common';
import { MongoModule } from 'nestjs-mongo';

import { UserModule } from './user/user.module';

@Module({
    imports: [MongoModule.forRoot({ uri: 'mongodb://localhost:27017/my-app' }), UserModule]
})
export class AppModule {}
```

When the options come from other providers, use `forRootAsync()` with a factory, or a class that implements `MongoOptionsFactory`:

```ts
import { ConfigModule, ConfigService } from '@nestjs/config';

MongoModule.forRootAsync({
    imports: [ConfigModule],
    inject: [ConfigService],
    useFactory: (config: ConfigService) => ({ uri: config.getOrThrow('MONGO_URI') })
});

@Injectable()
export class MongoConfig implements MongoOptionsFactory {
    constructor(private readonly config: ConfigService) {}

    createMongoOptions() {
        return { uri: this.config.getOrThrow('MONGO_URI') };
    }
}

MongoModule.forRootAsync({ imports: [ConfigModule], useClass: MongoConfig }); // or useExisting
```

The database is the one in the uri. The client is connected when the application starts and closed when it shuts down.

Options of the module, besides the driver options:

| Option             | Does                                                                                                                                                  |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| `exceptionFactory` | builds the error thrown when an entity is not valid (default: an `EntityValidationException`, a `400 Bad Request`)                                    |
| `autoIndex`        | creates the indexes of the models when they are registered (default `true`)                                                                           |
| `syncIndexes`      | also drops the indexes that are not declared, and recreates the changed ones (default `false`), see [indexes](https://github.com/Pop-Code/nestjs-mongo/wiki/Validation-and-indexes#index) |
| `schemaValidation` | sets a `$jsonSchema` validator on the collections, see [schema validation](https://github.com/Pop-Code/nestjs-mongo/wiki/Validation-and-indexes#schema-validation) |
| `migrations`, `migrationsRun` | runs the pending [migrations](https://github.com/Pop-Code/nestjs-mongo/wiki/Migrations) when the module starts                            |

## Define a model

A model is a class that extends `Entity` and has a `@Collection`. `Entity` adds `_id`, `createdAt` and `updatedAt`.

Every persisted property needs a class-validator decorator: properties without one are not written on save
(validation runs with `whitelist: true`). Use `@Allow()` for a property without rules.

```ts
// user/user.entity.ts
import { IsEmail, IsOptional, IsString } from 'class-validator';
import { Collection, Entity, IsUnique } from 'nestjs-mongo';

@Collection('users')
export class User extends Entity {
    @IsEmail()
    @IsUnique() // validation + unique index
    email: string;

    @IsString()
    name: string;

    @IsString()
    @IsOptional()
    bio?: string;
}
```

## Register the model and use its repository

`MongoModule.forFeature()` registers the models: it creates the collection and the indexes, and provides a repository for each model.

```ts
// user/user.module.ts
import { Module } from '@nestjs/common';
import { MongoModule } from 'nestjs-mongo';

import { User } from './user.entity';
import { UserService } from './user.service';

@Module({
    imports: [MongoModule.forFeature({ models: [User] })],
    providers: [UserService],
    exports: [UserService]
})
export class UserModule {}
```

```ts
// user/user.service.ts
import { Injectable } from '@nestjs/common';
import { ObjectId } from 'mongodb';
import { EntityRepository, InjectEntityRepository } from 'nestjs-mongo';

import { User } from './user.entity';

@Injectable()
export class UserService {
    constructor(@InjectEntityRepository(User) private readonly users: EntityRepository<User>) {}

    async register(email: string, name: string) {
        const user = this.users.fromPlain({ email, name });
        return await this.users.save(user); // validates, then inserts: user._id is set
    }

    async findById(id: ObjectId) {
        return await this.users.findById(id); // a User instance, or undefined
    }

    async get(id: ObjectId) {
        return await this.users.findOneOrFail({ _id: id }); // throws a 404 EntityNotFoundException
    }

    async rename(user: User, name: string) {
        return await this.users.patch(user, { name }); // validates, then writes only name
    }

    async findByName(name: string) {
        const cursor = await this.users.find({ name }, { sort: { createdAt: -1 } });
        return await cursor.toArray(); // User[]
    }
}
```

Next: [Entities and repositories](https://github.com/Pop-Code/nestjs-mongo/wiki/Entities-and-repositories)
