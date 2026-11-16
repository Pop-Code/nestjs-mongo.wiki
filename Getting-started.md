This page builds the smallest application: one connection, one model, and a service that saves and finds users.

## 1. Connect

Register the connection once, in the root module:

```ts
// app.module.ts
import { Module } from '@nestjs/common';
import { MongoModule } from 'nestjs-mongo';

import { UserModule } from './user/user.module';

@Module({
    imports: [MongoModule.forRoot({ uri: 'mongodb://localhost:27017/shop' }), UserModule]
})
export class AppModule {}
```

The database is the one of the uri (`shop`). The client connects when the application starts, and closes when it shuts down.
To read the uri from a config service, see [Configuration](https://github.com/Pop-Code/nestjs-mongo/wiki/Configuration).

## 2. Define a model

A model is a class that extends `Entity`, with a `@Collection` and class-validator decorators:

```ts
// user/user.entity.ts
import { IsEmail, IsString } from 'class-validator';
import { Collection, Entity, IsUnique } from 'nestjs-mongo';

@Collection('users')
export class User extends Entity {
    @IsEmail()
    @IsUnique()
    email: string;

    @IsString()
    name: string;
}
```

`Entity` adds the `_id`, `createdAt` and `updatedAt` properties.

## 3. Register the model

`MongoModule.forFeature()` creates the collection and its indexes, and provides a repository for each model:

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

## 4. Use the repository

```ts
// user/user.service.ts
import { Injectable } from '@nestjs/common';
import { ObjectId } from 'mongodb';
import { EntityRepository, InjectRepository } from 'nestjs-mongo';

import { User } from './user.entity';

@Injectable()
export class UserService {
    constructor(@InjectRepository(User) private readonly users: EntityRepository<User>) {}

    async register(email: string, name: string): Promise<User> {
        const user = Object.assign(new User(), { email, name });
        return await this.users.save(user); // validated, then inserted: user._id is set
    }

    async get(id: ObjectId): Promise<User> {
        return await this.users.findOneOrFail({ _id: id }); // a 404 when it does not exist
    }

    async rename(user: User, name: string): Promise<User> {
        return await this.users.patch(user, { name }); // validated, then only name is written
    }
}
```

An invalid user (a wrong email, an email already used) makes `save()` throw a `400 Bad Request`.

## What to read next

- [Models](https://github.com/Pop-Code/nestjs-mongo/wiki/Models): the rules of a model, and the models of the other guides.
- [Finding entities](https://github.com/Pop-Code/nestjs-mongo/wiki/Finding-entities) and [Saving entities](https://github.com/Pop-Code/nestjs-mongo/wiki/Saving-entities).

Next: [Configuration](https://github.com/Pop-Code/nestjs-mongo/wiki/Configuration)
