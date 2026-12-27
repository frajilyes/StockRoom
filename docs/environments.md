# Environments: the `v2.0.0` branch, the local stack, staging

> **The task:** a `v2.0.0` branch in the GitHub repository, a staging service on
> Render that answers at its URL, and `docker compose up` starting PostgreSQL
> and Redis with the app connecting to both.
>
> **Status on 28 December 2026: two of the three are done and proved. The Render
> service is not deployed** — there is no Render credential on this machine, so
> the dashboard cannot be opened from here. What could be established about
> Render without one is below, and what is left is a short list of clicks.

## 1. The branch — done

`v2.0.0` was created from `main` at commit `202821b` and pushed to
`origin`:

```
202821bddf29bea8c48f92aa891682ac007d0311  refs/heads/main
202821bddf29bea8c48f92aa891682ac007d0311  refs/heads/v2.0.0
```

Both refs point at the same commit, which is what "a branch from main" means on
the day it is cut. Release 2.0 work lands on `v2.0.0`; `main` keeps carrying
Release 1.0 and the `v1.0.0` tag (D68).

## 2. The local stack — done, and proved

`docker compose up` brings up PostgreSQL 18 and Redis 8, and the app reaches
both. Run from a stopped state on 28 December 2026, in this order:

| Step | Command | What came back |
| ---- | ------- | -------------- |
| 1 | `docker compose down` | both containers and the network removed |
| 2 | `docker compose up -d --wait` | `stockroom-postgres` healthy, `stockroom-redis` healthy, 6 seconds; ports `5442->5432` and `6389->6379` |
| 3 | `npm run api:start` | listening on `3001` |
| 4 | `curl /api/v1/health` | `{"status":"ok","database":"up","redis":"up","time":"2026-12-27T23:15:44.466Z"}`, HTTP 200 in 150 ms |
| 5 | `npm run db:check` | `Kashvi ledger: 27 checks passed` |
| 6 | `npm run api:check` | `119 checks passed, 0 failed` |

Step 4 is the acceptance point itself, and it is not a container healthcheck:
[`server/routes/health.ts`](../server/routes/health.ts) runs `SELECT 1` through
Prisma and opens a socket to Redis to send a real `PING`, so `database: up` and
`redis: up` mean the **app** connected, not that Docker thinks the containers
are well. Steps 5 and 6 then put the whole suite through the same two
containers.

Two things were fixed today to make that true on a machine other than this one:

- **`.env.example` is now in the repository.** `.env` is gitignored and no
  example existed, so a fresh clone had no `DATABASE_URL`: `docker compose up`
  started both containers and the app then refused to start at all —
  `server/env.ts` throws `Missing environment variable: DATABASE_URL`. Copy it
  to `.env` and the stack matches the one the table above was run on.
- **The compose project is named.** `docker-compose.yml` now opens with
  `name: stockroom`. The project directory is reached through a symlink
  (`OneDrive`), and Compose was warning that it had inferred the project name
  from one; an inferred name is what container and volume names hang off, so it
  is better written down than guessed.

The ports are deliberate: `5442` and `6389`, not `5432` and `6379`, so the
stack does not collide with a PostgreSQL or Redis already installed on a
developer's machine.

## 3. Staging on Render — not deployed

**The dashboard cannot be opened from here.** There is no Render credential on
this machine — no API key in the environment, no `render` CLI, no stored
session — and signing into the client's or the team's Render account is not
something this machine can do on its own. So step 2 of the task was done the
only way it can be done from outside: by asking the public internet what is
already published under the blueprint's name.

### What the probe shows, on 27 and 28 December 2026

The old blueprint's service name gives the hostname
`stockroom-api-staging.onrender.com`. **It answers, and it is not this API.**

| Probe | That host | This API |
| ----- | --------- | -------- |
| `GET /api/v1/health` | `{"status":"ok"}` — one field | `{"status":"ok","database":"up","redis":"up","time":"…"}` — four |
| `GET /api/v1/nope` | Express's default HTML page, `Cannot GET /api/v1/nope` | `{"error":"Unknown route: GET /api/v1/nope"}` |
| First call of the day | timed out at 45 seconds; the next answered in 0.45 s | — |
| Response headers | `x-render-origin-server: Render`, `rndr-id`, `x-powered-by: Express` | — |

So some other team's Express app holds that name on Render, which matches what
was already recorded in [`submission.md`](submission.md) section 4 on 16 and 18
December: LogicVeda sets this project for several teams, and a Render hostname
is first come, first served. The 45-second first call is the free plan going to
sleep, which expectation 10.1 will have to live with whatever name we end up on.

An unassigned Render hostname answers differently from a taken one, and that is
how the new names were checked:

```
x-render-routing: no-server      <- nothing is published there
x-render-origin-server: Render   <- a service answers there
```

`kashvi-stockroom-api-staging.onrender.com` returns `no-server` as of today, so
the name is free.

### What changed in the blueprint

[`render.yaml`](../render.yaml) on this branch now describes the Release 2.0
staging environment:

| Change | Why |
| ------ | --- |
| Services renamed to `kashvi-stockroom-api-staging`, `kashvi-stockroom-db-staging`, `kashvi-stockroom-redis-staging` | the old name is taken by someone else's service, so the URL the blueprint implies was never going to be ours |
| `branch: v2.0.0` | staging follows the release it is staging |
| `npx prisma db seed` added to the build command | the build stopped at `migrate deploy`, so a deployed database held no user and there was nothing to sign in with — the gap listed against "live address with a test login per role" in [`submission.md`](submission.md). The seed is written with upserts, so it is safe on every deploy |
| `SEED_PASSWORD` added as `sync: false` | Render asks for the value when the blueprint is applied, so the team chooses the password the client's test logins use instead of inheriting the default in `prisma/seed.ts` |

`PORT` needs nothing: `server/env.ts` already reads Render's `PORT` before
`API_PORT`.

### What is left to do, in the dashboard

1. Render → **New → Blueprint**, connect `frajilyes/stockroom`, choose branch
   **`v2.0.0`**.
2. Set **`SEED_PASSWORD`** when Render asks; everything else in the blueprint is
   filled in or generated.
3. Apply, and wait for the first build: `npm ci`, `prisma generate`,
   `migrate deploy`, `db seed`.
4. Open `https://kashvi-stockroom-api-staging.onrender.com/api/v1/health` and
   check that it answers **four** fields with `database` and `redis` both `up`.
   One field means the browser is on the other team's service, not ours.
5. Record the real URL here and in [`submission.md`](submission.md) section 4,
   which says today that no address exists.

Two limits survive the deploy, and neither is a Render setting: the blueprint
publishes the **API alone**, so there are still no screens for the client to
click, and the **free plan sleeps**, so the first request of the day costs the
45 seconds measured above.

## Questions

| No. | Question | Why it blocks |
| --- | -------- | ------------- |
| Q34 | Which Render account or team owns StockRoom's staging, and who holds the credential? | Nothing on this machine can reach the dashboard, so neither "does a staging service already exist" nor "did the blueprint ever apply" can be answered from here. The only thing that can be checked without a login is whether a hostname answers, and the obvious hostname belongs to another team |
| Q35 | Does staging track `v2.0.0` or `main` once Release 2.0 work starts? | The blueprint on this branch says `v2.0.0`, which is the useful answer while 2.0 is being built. If the client is shown staging as the live system, it has to follow whichever branch the client's walkthrough is run against, and that is a decision, not a default |
