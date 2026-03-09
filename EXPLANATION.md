# Explanation

## What was the bug?

In `httpClient.ts`, the `request` method failed to set the `Authorization` header when `oauth2Token` was a plain object instead of an `OAuth2Token` class instance.

## Why did it happen?

The refresh condition on lines 21-24 combined a truthiness check with an `instanceof` guard:

```ts
if (
  !this.oauth2Token ||
  (this.oauth2Token instanceof OAuth2Token && this.oauth2Token.expired)
)
```

When `oauth2Token` is a plain object like `{ accessToken: "stale", expiresAt: 0 }`:

- `!this.oauth2Token` evaluates to `false` (the object is truthy).
- `this.oauth2Token instanceof OAuth2Token` evaluates to `false` (it is not a class instance), short-circuiting the `&&` to `false`.

So the overall condition is `false`, and `refreshOAuth2()` is never called. Then, on line 28, `this.oauth2Token instanceof OAuth2Token` is again `false`, so no `Authorization` header is set either. The token is silently ignored.

## Why does the fix solve it?

The fix restructures the condition into three independent OR clauses:

```ts
if (
  !this.oauth2Token ||
  !(this.oauth2Token instanceof OAuth2Token) ||
  this.oauth2Token.expired
)
```

Now, any token that is not a proper `OAuth2Token` instance triggers a refresh, which replaces it with a valid instance. The subsequent `instanceof` check on line 28 then succeeds and sets the header correctly.

## One edge case tests still don't cover

The tests don't cover the scenario where `refreshOAuth2()` itself fails or throws an error (e.g., network failure during token refresh), which could leave `oauth2Token` in an inconsistent state.
