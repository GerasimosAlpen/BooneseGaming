<p align="center">
  <a href="http://nestjs.com/" target="blank"><img src="https://nestjs.com/img/logo-small.svg" width="120" alt="Nest Logo" /></a>
</p>

[circleci-image]: https://img.shields.io/circleci/build/github/nestjs/nest/master?token=abc123def456
[circleci-url]: https://circleci.com/gh/nestjs/nest

  <p align="center">A progressive <a href="http://nodejs.org" target="_blank">Node.js</a> framework for building efficient and scalable server-side applications.</p>
    <p align="center">
<a href="https://www.npmjs.com/~nestjscore" target="_blank"><img src="https://img.shields.io/npm/v/@nestjs/core.svg" alt="NPM Version" /></a>
<a href="https://www.npmjs.com/~nestjscore" target="_blank"><img src="https://img.shields.io/npm/l/@nestjs/core.svg" alt="Package License" /></a>
<a href="https://www.npmjs.com/~nestjscore" target="_blank"><img src="https://img.shields.io/npm/dm/@nestjs/common.svg" alt="NPM Downloads" /></a>
<a href="https://circleci.com/gh/nestjs/nest" target="_blank"><img src="https://img.shields.io/circleci/build/github/nestjs/nest/master" alt="CircleCI" /></a>
<a href="https://discord.gg/G7Qnnhy" target="_blank"><img src="https://img.shields.io/badge/discord-online-brightgreen.svg" alt="Discord"/></a>
<a href="https://opencollective.com/nest#backer" target="_blank"><img src="https://opencollective.com/nest/backers/badge.svg" alt="Backers on Open Collective" /></a>
<a href="https://opencollective.com/nest#sponsor" target="_blank"><img src="https://opencollective.com/nest/sponsors/badge.svg" alt="Sponsors on Open Collective" /></a>
  <a href="https://paypal.me/kamilmysliwiec" target="_blank"><img src="https://img.shields.io/badge/Donate-PayPal-ff3f59.svg" alt="Donate us"/></a>
    <a href="https://opencollective.com/nest#sponsor"  target="_blank"><img src="https://img.shields.io/badge/Support%20us-Open%20Collective-41B883.svg" alt="Support us"></a>
  <a href="https://twitter.com/nestframework" target="_blank"><img src="https://img.shields.io/twitter/follow/nestframework.svg?style=social&label=Follow" alt="Follow us on Twitter"></a>
</p>
  <!--[![Backers on Open Collective](https://opencollective.com/nest/backers/badge.svg)](https://opencollective.com/nest#backer)
  [![Sponsors on Open Collective](https://opencollective.com/nest/sponsors/badge.svg)](https://opencollective.com/nest#sponsor)-->

## Description

[Nest](https://github.com/nestjs/nest) framework TypeScript starter repository.

## Project setup

```bash
$ npm install
```

## Compile and run the project

```bash
# development
$ npm run start

# watch mode
$ npm run start:dev

# production mode
$ npm run start:prod
```

## Run tests

```bash
# unit tests
$ npm run test

# e2e tests
$ npm run test:e2e

# test coverage
$ npm run test:cov
```

## Task 1: Jest Unit Testing

### Implementation
Automated tests for the purchase transaction workflow live in `src/transactions/transactions.controller.spec.ts` using Jest and `supertest` against `TransactionsModule` and `SqliteService`:

```
POST http://localhost:3030/transactions/purchase
```

| Hook / Helper | Purpose |
|---|---|
| `beforeAll` | Initializes `TransactionsModule` as a NestJS testing app and resolves `SqliteService` |
| `beforeEach` | Clears `transactions` and resets `game_keys` status to `'AVAILABLE'` |
| `afterAll` | Restores database state and closes the NestJS application |

### Test Scenarios

| Scenario | Request / Setup | Expected Result |
|---|---|---|
| Successful Purchase | `POST /transactions/purchase` with `userId: 2`, `gameId: 1` | Returns `201`, response body contains `key`, and `game_keys.status` updates to `'SOLD'` |
| Out of Stock Validation | Marks all keys for `gameId: 2` as `'SOLD'`, then calls `POST /transactions/purchase` | Returns `400` and row count in `transactions` stays unchanged |
| Not Found Game | `POST /transactions/purchase` with `userId: 2`, `gameId: 9999` | Returns `404` |

### How to Run
1. Install dependencies (if not installed yet):
   ```bash
   npm install
   ```
2. Run the Jest test suite:
   ```bash
   npm run test
   ```

## Task 2: Load Testing with Grafana k6

### Implementation
The k6 load test script is located at `test-load.js` in the project root and targets the game catalog endpoint:

```
GET http://localhost:3030/games
```

Each Virtual User sends a `GET` request, checks that the response status is `200`, and waits `0.5` seconds (`sleep(0.5)`) between iterations.

### Load Configuration (`test-load.js`)

| Setting | Value |
|---|---|
| Ramp-up Stage | `0` to `50` VUs over `15s` |
| Steady Load Stage | Hold `50` VUs for `30s` |
| Ramp-down Stage | `50` to `0` VUs over `15s` |
| `http_req_duration` Threshold | `p(95) < 250ms` |
| `http_req_failed` Threshold | `rate < 0.02` (`< 2%`) |

### How to Run
1. Install Grafana k6 (`2.0.0` or compatible) and start the NestJS backend:
   ```bash
   npm run start:dev
   ```
2. In a separate terminal at the project root, run the load test:
   ```bash
   k6 run test-load.js
   ```
3. Verify both `http_req_duration` and `http_req_failed` thresholds pass with exit code `0`.

## Task 3: Prometheus Telemetry Metrics

### Implementation
The application exposes raw Prometheus-format metrics at:

```
GET http://localhost:3030/metrics
```

Built with [`prom-client`](https://github.com/siimon/prom-client) in the `src/metrics/` module:

| File | Purpose |
|---|---|
| `metrics.module.ts` | Registers the service and controller; imported in `app.module.ts` |
| `metrics.service.ts` | Creates a `Registry` and calls `collectDefaultMetrics()` to collect Node.js process metrics |
| `metrics.controller.ts` | `GET /metrics` route; returns the metrics with the registry's `Content-Type` header |

Key metrics used by the Grafana dashboard (Task 4):

| Metric | Description |
|---|---|
| `process_resident_memory_bytes` | Memory used by the application (bytes) |
| `process_start_time_seconds` | Process start time (used to calculate uptime) |
| `process_cpu_seconds_total` | Total CPU time consumed (used for CPU usage) |

### Prometheus Configuration (`prometheus.yml`)

| Setting | Value |
|---|---|
| Target | `localhost:3030` |
| Metrics Path | `/metrics` |
| Scrape Interval | `5s` |

### How to Run
1. Install dependencies and start the app:
   ```
   npm install
   npm run start
   ```
2. Download the Prometheus binary from https://prometheus.io/download and extract it.
3. From the Prometheus folder, run:
   ```
   .\prometheus.exe --config.file="<path to project>\prometheus.yml"
   ```
4. Open http://localhost:9090/targets and make sure the `boonese-gaming` job is **UP**.
5. (Optional) In the Query tab, run `process_resident_memory_bytes` to see the data.

## Task 4: Grafana Dashboard

### Implementation
The dashboard layout is exported for external sharing in `boonese-gaming-dashboard.json` (Grafana OSS `13.0.2`) and reads telemetry scraped by Prometheus in Task 3.

### Dashboard Panels (`boonese-gaming-dashboard.json`)

| Panel | Visualization | PromQL Query | Unit |
|---|---|---|---|
| Memory Usage | Gauge | `process_resident_memory_bytes / 1000 / 1000` | `decmbytes` (MB) |
| Process Uptime | Stat | `time() - process_start_time_seconds` | `dtdhms` (Duration `d hh:mm:ss`) |
| CPU Usage | Time Series | `rate(process_cpu_seconds_total[1m]) * 100` | `percent` (`%`) |

### How to Run
1. Start the NestJS backend (`npm run start:dev`) and Prometheus (`prometheus.yml`) from Task 3.
2. Start Grafana OSS (`http://localhost:3000`) and add a **Prometheus** data source pointing to your Prometheus server (`http://localhost:9090`, or `http://host.docker.internal:9090` if Grafana runs in Docker).
3. Open **Dashboards -> New -> Import**, upload `boonese-gaming-dashboard.json`, and map the Prometheus data source.
4. Set the time range to **Last 5 minutes** with a `5s` refresh interval, then run `k6 run test-load.js` to observe Memory Usage, Process Uptime, and CPU Usage update live.

## Deployment

When you're ready to deploy your NestJS application to production, there are some key steps you can take to ensure it runs as efficiently as possible. Check out the [deployment documentation](https://docs.nestjs.com/deployment) for more information.

If you are looking for a cloud-based platform to deploy your NestJS application, check out [Mau](https://mau.nestjs.com), our official platform for deploying NestJS applications on AWS. Mau makes deployment straightforward and fast, requiring just a few simple steps:

```bash
$ npm install -g @nestjs/mau
$ mau deploy
```

With Mau, you can deploy your application in just a few clicks, allowing you to focus on building features rather than managing infrastructure.

## Resources

Check out a few resources that may come in handy when working with NestJS:

- Visit the [NestJS Documentation](https://docs.nestjs.com) to learn more about the framework.
- For questions and support, please visit our [Discord channel](https://discord.gg/G7Qnnhy).
- To dive deeper and get more hands-on experience, check out our official video [courses](https://courses.nestjs.com/).
- Deploy your application to AWS with the help of [NestJS Mau](https://mau.nestjs.com) in just a few clicks.
- Visualize your application graph and interact with the NestJS application in real-time using [NestJS Devtools](https://devtools.nestjs.com).
- Need help with your project (part-time to full-time)? Check out our official [enterprise support](https://enterprise.nestjs.com).
- To stay in the loop and get updates, follow us on [X](https://x.com/nestframework) and [LinkedIn](https://linkedin.com/company/nestjs).
- Looking for a job, or have a job to offer? Check out our official [Jobs board](https://jobs.nestjs.com).

## Support

Nest is an MIT-licensed open source project. It can grow thanks to the sponsors and support by the amazing backers. If you'd like to join them, please [read more here](https://docs.nestjs.com/support).

## Stay in touch

- Author - [Kamil Myśliwiec](https://twitter.com/kammysliwiec)
- Website - [https://nestjs.com](https://nestjs.com/)
- Twitter - [@nestframework](https://twitter.com/nestframework)

## License

Nest is [MIT licensed](https://github.com/nestjs/nest/blob/master/LICENSE).
