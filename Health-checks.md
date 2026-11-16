`MongoHealthIndicator` checks the connections with [`@nestjs/terminus`](https://docs.nestjs.com/recipes/terminus) (v11 or v12).
It is imported from `nestjs-mongo/terminus`, so the main entry point does not need terminus.

## Install

```bash
npm install @nestjs/terminus
```

## Add the health check

```ts
import { Controller, Get, Module } from '@nestjs/common';
import { HealthCheck, HealthCheckService, TerminusModule } from '@nestjs/terminus';
import { MongoHealthIndicator } from 'nestjs-mongo/terminus';

@Controller('health')
export class HealthController {
    constructor(
        private readonly health: HealthCheckService,
        private readonly mongo: MongoHealthIndicator
    ) {}

    @Get()
    @HealthCheck()
    check() {
        return this.health.check([
            () => this.mongo.pingCheck('mongo'),
            () => this.mongo.pingCheck('analytics', { connectionName: 'analytics', timeout: 3000 })
        ]);
    }
}

@Module({
    imports: [TerminusModule],
    controllers: [HealthController],
    providers: [MongoHealthIndicator]
})
export class HealthModule {}
```

## Options

`pingCheck(key, options)` runs the `ping` command on a connection: the indicator is `up` when the server answers before the `timeout`
(1000 ms by default), and `down` with the error message otherwise (`timeout of 1000ms exceeded`, an unknown connection...).

Without terminus, the `ping()` method of the `EntityManager` resolves `true` when the server answers.

Next: [Testing](https://github.com/Pop-Code/nestjs-mongo/wiki/Testing)
