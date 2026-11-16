## Install

The package is hosted on [npm](https://www.npmjs.com/package/nestjs-mongo):

```bash
npm install nestjs-mongo mongodb class-validator
# or
yarn add nestjs-mongo mongodb class-validator
```

`@nestjs/common`, `@nestjs/core`, `mongodb`, `class-validator` and `reflect-metadata` are peer dependencies:
your application provides them, so there is only one copy of each.

## Enable the decorators

A NestJS project already has these options in its `tsconfig.json`:

```json
{
    "compilerOptions": {
        "experimentalDecorators": true,
        "emitDecoratorMetadata": true
    }
}
```

## Requirements

| nestjs-mongo | NestJS     | mongodb driver | MongoDB server | Node.js  |
| ------------ | ---------- | -------------- | -------------- | -------- |
| 0.17.x       | 10, 11, 12 | 7.x            | 4.4 to 9.0     | >= 22.12 |
| 0.16.x       | 10, 11, 12 | 7.x            | 4.4 to 9.0     | >= 22.12 |
| 0.15.x       | 11         | 6.x            | 4.0 to 8.0     | >= 20    |
| 0.14.x       | 8, 9       | 4.x            | 3.6 to 6.0     | >= 14    |

[Transactions](https://github.com/Pop-Code/nestjs-mongo/wiki/Transactions) and [change streams](https://github.com/Pop-Code/nestjs-mongo/wiki/Change-streams)
require a replica set. A single node replica set is fine for development:

```bash
docker run -d --name mongo -p 27017:27017 mongo:8.0 --replSet rs0
docker exec mongo mongosh --quiet --eval 'rs.initiate({ _id: "rs0", members: [{ _id: 0, host: "localhost:27017" }] })'
```

## Optional packages

Install them only for the features that use them:

| Package                                                    | For                                                                       |
| ---------------------------------------------------------- | ------------------------------------------------------------------------- |
| `@nestjs/terminus` 11 or 12                                | [Health checks](https://github.com/Pop-Code/nestjs-mongo/wiki/Health-checks) |
| `@nestjs/testing`, `mongodb-memory-server`                 | [Testing](https://github.com/Pop-Code/nestjs-mongo/wiki/Testing)          |

Upgrading? See [Upgrade to v0.17](https://github.com/Pop-Code/nestjs-mongo/wiki/Upgrade-to-v0.17) (from v0.16), or
[Upgrade to v0.16](https://github.com/Pop-Code/nestjs-mongo/wiki/Upgrade-to-v0.16) first (from v0.14 or v0.15).

Next: [Getting started](https://github.com/Pop-Code/nestjs-mongo/wiki/Getting-started)
