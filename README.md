# @jesusbenagal-hub/nest-auth

Verifies the hub's access tokens in any NestJS API. Every route needs a valid
token unless it is marked `@Public()`, and `@RequireAppRole()` asks for a
role in the API's app.

## Install

GitHub Packages asks for a token even to install public packages.

1. Create a **classic** personal access token with `read:packages` (or
   `write:packages` to publish) and put it in your user config, `~/.npmrc`,
   never in a repo:

   ```ini
   //npm.pkg.github.com/:_authToken=<token>
   ```

2. Tell the API where the `@jesusbenagal-hub` scope lives, in its `.npmrc`:

   ```ini
   @jesusbenagal-hub:registry=https://npm.pkg.github.com
   ```

3. Install it. `@nestjs/common` and `@nestjs/core` (12.5 or later) come from
   the API:

   ```sh
   pnpm add @jesusbenagal-hub/nest-auth
   ```

## Use

Import the module once, in the API's `AppModule`:

```ts
NestAuthModule.forRoot({
  issuer: "hub-auth",
  jwks: new URL("https://<auth-service>/.well-known/jwks.json"),
  appId: "gastos",
});
```

Use `forRootAsync` when the options come from another provider, such as
`ConfigService`.

Then mark the routes:

```ts
@Controller("expenses")
@RequireAppRole(AppRole.Reader)
export class ExpensesController {
  @Get()
  findAll(@CurrentUser() user: HubUser) {}

  @Post()
  @RequireAppRole(AppRole.Editor)
  create() {}
}

@Controller("health")
@Public()
export class HealthController {}
```

| Request                                                       | Response |
| ------------------------------------------------------------- | -------- |
| No token, or an invalid or expired one                        | 401      |
| A role lower than the route needs                             | 403      |
| `@RequireAppRole()` without `appId` or on a `@Public()` route | 500      |

A `hub_admin` passes any `@RequireAppRole()`.

## Publish

Raise `version` in `package.json`, commit, and run `pnpm publish`: it builds
`dist/` first (`prepack`) and sends it to GitHub Packages (`publishConfig`).
