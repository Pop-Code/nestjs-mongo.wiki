# nestjs-mongo WIKI

nestjs-mongo is an ORM for [NestJS](https://nestjs.com) on top of the official [mongodb driver](https://www.mongodb.com/docs/drivers/node/current/).
It does not hide the driver: queries are typed mongodb filters and cursors are native cursors. It adds:

- **Models** as TypeScript classes, validated with [class-validator](https://github.com/typestack/class-validator), with embedded documents
- **Repositories** injected per model, and an **entity manager** per connection
- **Queries and updates**: `findById`, `findOneOrFail`, `exists`, `paginate`, `updateOne`, `findOneAndUpdate`, `upsert`, `bulkWrite`, `aggregate`...
- **Partial updates** (`patch`), **optimistic locking** (`@Version`) and **soft delete** (`@DeletedAt`)
- **Lifecycle hooks** (`@BeforeInsert`, `@AfterUpdate`, `@AfterLoad`...)
- **Relationships** between models (`ObjectId` references), with validation, cascade delete, and loading in one query
- **Indexes**, **unique** validation and a **`$jsonSchema`** validator declared with decorators
- **Transactions** shared across all the operations of a request, and `@Transactional()` methods
- **Migrations**, a **health indicator** for `@nestjs/terminus`, and **testing** helpers
- **Change streams** helpers, **pipes** for route parameters, and **serialization**

* [Install](https://github.com/Pop-Code/nestjs-mongo/wiki/Install-from-npm)
* [Getting started](https://github.com/Pop-Code/nestjs-mongo/wiki/Getting-started)
* [Entities and repositories](https://github.com/Pop-Code/nestjs-mongo/wiki/Entities-and-repositories)
* [Queries and updates](https://github.com/Pop-Code/nestjs-mongo/wiki/Queries-and-updates)
* [Relationships](https://github.com/Pop-Code/nestjs-mongo/wiki/Relationships)
* [Validation and indexes](https://github.com/Pop-Code/nestjs-mongo/wiki/Validation-and-indexes)
* [Lifecycle hooks](https://github.com/Pop-Code/nestjs-mongo/wiki/Lifecycle-hooks)
* [Soft delete and versioning](https://github.com/Pop-Code/nestjs-mongo/wiki/Soft-delete-and-versioning)
* [Transactions](https://github.com/Pop-Code/nestjs-mongo/wiki/Transactions)
* [Serialization](https://github.com/Pop-Code/nestjs-mongo/wiki/Serialization)
* [Change streams](https://github.com/Pop-Code/nestjs-mongo/wiki/Change-streams)
* [Multiple connections](https://github.com/Pop-Code/nestjs-mongo/wiki/Multiple-connections)
* [Migrations](https://github.com/Pop-Code/nestjs-mongo/wiki/Migrations)
* [Health checks](https://github.com/Pop-Code/nestjs-mongo/wiki/Health-checks)
* [Testing](https://github.com/Pop-Code/nestjs-mongo/wiki/Testing)
* [Upgrade to v0.17](https://github.com/Pop-Code/nestjs-mongo/wiki/Upgrade-to-v0.17)
* [Upgrade to v0.16](https://github.com/Pop-Code/nestjs-mongo/wiki/Upgrade-to-v0.16)
* [API](https://pop-code.github.io/nestjs-mongo)
* [Changelog](https://github.com/Pop-Code/nestjs-mongo/blob/master/CHANGELOG.md)
