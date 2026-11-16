The built package is hosted on [npm](https://www.npmjs.com/package/nestjs-mongo), you can install it using npm or yarn

```bash
npm install nestjs-mongo mongodb class-validator --save
```

Or using yarn

```bash
yarn add nestjs-mongo mongodb class-validator
```

`@nestjs/common`, `@nestjs/core`, `mongodb`, `class-validator` and `reflect-metadata` are peer dependencies:
your application provides them, so there is only one copy of each.

Enable decorators in your `tsconfig.json` (a NestJS project already does):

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
| 0.15.x       | 10, 11, 12 | 7.x            | 4.4 to 9.0     | >= 22.12 |
| 0.14.x       | 8, 9       | 4.x            | 3.6 to 6.0     | >= 14    |

Transactions and change streams require a replica set (a single node replica set is fine for development).

Upgrading from v0.14? See [Upgrade from v0.14 to v0.15](https://github.com/Pop-Code/nestjs-mongo/wiki/Upgrade-from-v0.14-to-v0.15).

Next: [Getting started](https://github.com/Pop-Code/nestjs-mongo/wiki/Getting-started)
