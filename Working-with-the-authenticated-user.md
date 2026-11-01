After authentication, `AuthUser` gives our application a small identity object without exposing tokens or response ciphers. These examples run inside a handler from the [[Quick start guide]].

## Protecting a page

```typescript
if (!auth.isLoggedIn()) auth.login();
const user = auth.getAuthUser();
```

The default redirect handler throws a control-flow signal. Runtime adapters catch it and send the redirect; execution does not continue into protected content. A custom redirect handler must preserve this behavior. Reading a user while logged out throws `NotLoggedInException`.

## Identifying a user

```typescript
const { id, email } = auth.getAuthUser();
```

Use the provider ID to associate local records. Email can change. Both properties are read-only. Updating local application data does not update the provider.

## Reading custom fields

```typescript
const displayName = user.getData('displayName') ?? 'Member';
const fields = user.getKvp();
```

Missing fields return `null`. `getKvp()` returns a copy of all fields. They are supplied through the response's optional `kvp` value. The PHP reference currently accepts only JSON arrays for response `kvp`, rejecting named JSON objects; this port preserves that restriction. Directly constructed user objects accept named fields. See `PARITY.md` in the client repository.

Escape values before inserting them into HTML; React text interpolation escapes them automatically.

## Keeping permissions in the application

Login identifies a visitor. The application must still check access to each private record or action, for example by loading an order using both its ID and the authenticated user's ID.

---

Next, see [[Responding to a new authentication]].
