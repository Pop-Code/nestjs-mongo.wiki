# nestjs-mongo WIKI

nestjs-mongo is a small ORM-like layer for [NestJS](https://nestjs.com) on top of the official [mongodb driver](https://www.mongodb.com/docs/drivers/node/current/).
It does not hide the driver: queries are plain mongodb filters and cursors are native cursors. It adds:

- **Models** as TypeScript classes, transformed with [class-transformer](https://github.com/typestack/class-transformer) and validated with [class-validator](https://github.com/typestack/class-validator)
- **Repositories** injected per model, and an **entity manager** per connection
- **Relationships** between models (`ObjectId` references), with validation, loading helpers and cascade delete
- **Indexes** and **unique** validation declared with decorators
- **Transactions** shared across all the operations of a request (async context)
- **Change streams** helpers, **pipes** for route parameters, and **serialization**

* [Install](https://github.com/Pop-Code/nestjs-mongo/wiki/Install-from-npm)
* [Getting started](https://github.com/Pop-Code/nestjs-mongo/wiki/Getting-started)
* [Entities and repositories](https://github.com/Pop-Code/nestjs-mongo/wiki/Entities-and-repositories)
* [Relationships](https://github.com/Pop-Code/nestjs-mongo/wiki/Relationships)
* [Validation and indexes](https://github.com/Pop-Code/nestjs-mongo/wiki/Validation-and-indexes)
* [Transactions](https://github.com/Pop-Code/nestjs-mongo/wiki/Transactions)
* [Serialization](https://github.com/Pop-Code/nestjs-mongo/wiki/Serialization)
* [Change streams](https://github.com/Pop-Code/nestjs-mongo/wiki/Change-streams)
* [Multiple connections](https://github.com/Pop-Code/nestjs-mongo/wiki/Multiple-connections)
* [Upgrade from v0.14 to v0.15](https://github.com/Pop-Code/nestjs-mongo/wiki/Upgrade-from-v0.14-to-v0.15)
* [API](https://pop-code.github.io/nestjs-mongo)
* [Changelog](https://github.com/Pop-Code/nestjs-mongo/blob/master/CHANGELOG.md)
