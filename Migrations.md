A migration changes the data or the collections of the database, once. The executed migrations are recorded in a collection (`migrations` by default),
and a lock prevents two processes from running them at the same time.

## Write migrations

```ts
// migrations.ts
import { Migration } from 'nestjs-mongo';

export const migrations: Migration[] = [
    {
        name: '2026-11-01-add-status',
        up: async (db) => {
            await db.collection('users').updateMany({ status: { $exists: false } }, { $set: { status: 'active' } });
        },
        down: async (db) => {
            await db.collection('users').updateMany({}, { $unset: { status: '' } });
        }
    },
    {
        name: '2026-11-02-move-addresses',
        transaction: true, // runs in a transaction (requires a replica set): use the session
        up: async (db, session) => {
            /* ... */
        }
    }
];
```

- The migrations run in the order of the list.
- The names must be unique: never rename or remove an executed migration.
- `down` is optional: a migration without `down` can not be reverted.
- With `transaction: true`, the migration runs in a transaction and receives its `session` (requires a replica set).

Run them in one of three ways.

## When the application starts

```ts
MongoModule.forRoot({
    uri: 'mongodb://localhost:27017/my-app',
    migrations,
    migrationsRun: true // runs the pending migrations before the models are registered
});
```

## From the command line

```bash
npx nestjs-mongo migrate status --uri mongodb://localhost:27017/my-app --migrations dist/migrations.js
npx nestjs-mongo migrate up --migrations dist/migrations.js     # with the MONGODB_URI environment variable
npx nestjs-mongo migrate down --migrations dist/migrations.js --steps 2
```

| Option                | Does                                                                                         |
| --------------------- | -------------------------------------------------------------------------------------------- |
| `--uri <uri>`         | the connection string (default: the `MONGODB_URI` environment variable)                      |
| `--migrations <file>` | a JavaScript module that exports the list of migrations (`migrations` or `default` export)   |
| `--collection <name>` | the collection of the executed migrations (default `migrations`)                             |
| `--steps <n>`         | `down`: the count of migrations to revert (default 1)                                        |

`status` lists each migration as `executed <date>` or `pending`. The command exits with code 1 on an error.
Compile the migrations first (`--migrations` loads a JavaScript module), or run the command with a TypeScript loader.

## From code

`MigrationRunner` runs the migrations from your code, for example from an admin endpoint or your own command. It needs the `EntityManager` of the connection:

```ts
import { Injectable } from '@nestjs/common';
import { EntityManager, InjectEntityManager, MigrationRunner } from 'nestjs-mongo';

import { migrations } from './migrations';

@Injectable()
export class MigrationService {
    private readonly runner: MigrationRunner;

    constructor(@InjectEntityManager() em: EntityManager) {
        this.runner = new MigrationRunner(em); // or new MigrationRunner(em, 'my_migrations') for another collection
    }

    async status() {
        return {
            executed: await this.runner.executed(), // [{ name, executedAt }]
            pending: await this.runner.pending(migrations) // the migrations not executed yet
        };
    }

    async migrate() {
        return await this.runner.up(migrations); // the names of the executed migrations
    }

    async rollback() {
        return await this.runner.down(migrations, 1); // the names of the reverted migrations
    }
}
```

`runCli(args)` runs the command line from code, for example in your own console command.

Next: [Health checks](https://github.com/Pop-Code/nestjs-mongo/wiki/Health-checks)
