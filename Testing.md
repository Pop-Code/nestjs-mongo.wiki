The helpers of `nestjs-mongo/testing` start a MongoDB server, create a testing module, and load fixtures.

```bash
npm install --save-dev @nestjs/testing mongodb-memory-server
```

```ts
import { TestingModule } from '@nestjs/testing';
import { EntityManager } from 'nestjs-mongo';
import {
    clearDatabase,
    createMongoTestingModule,
    loadFixtures,
    MongoMemoryServer,
    startMongoMemoryServer
} from 'nestjs-mongo/testing';

let server: MongoMemoryServer;
let app: TestingModule;
let em: EntityManager;

beforeAll(async () => {
    server = await startMongoMemoryServer({ dbName: 'test' }); // the MongoDB binary is downloaded on the first start
    ({ module: app, em } = await createMongoTestingModule({
        uri: server.uri,
        models: [User, Post],
        providers: [UserService]
    }));
});

beforeEach(async () => {
    await clearDatabase(em);
    await loadFixtures(em, User, [
        { email: 'ada@example.com', name: 'Ada' },
        { email: 'alan@example.com', name: 'Alan' }
    ]);
});

it('finds a user', async () => {
    expect(await app.get(UserService).findByEmail('ada@example.com')).toBeInstanceOf(User);
});

afterAll(async () => {
    await app.close();
    await server.stop();
});
```

| Helper                                  | Does                                                                                                                          |
| --------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `startMongoMemoryServer(options)`       | starts an in-memory single node replica set (transactions and change streams work), returns `{ uri, stop }`. Options: `version`, `dbName` |
| `createMongoTestingModule(options)`     | compiles and initializes a testing module with `MongoModule.forRoot({ uri, ...options })` and `forFeature({ models })`, returns `{ module, em }`. Options: `uri`, `models`, `options`, `imports`, `providers`, `controllers` |
| `loadFixtures(em, Model, data, options)` | loads the plain objects as entities of the model, validates and inserts them, returns the entities                           |
| `clearDatabase(em)`                     | removes the documents of the registered models (the collections and their indexes are kept)                                   |

`startMongoMemoryServer()` needs `mongodb-memory-server` or `mongodb-memory-server-core`. To test against your own server (a container in CI, for example),
pass its uri to `createMongoTestingModule()` instead.

Next: [Upgrade to v0.17](https://github.com/Pop-Code/nestjs-mongo/wiki/Upgrade-to-v0.17)
