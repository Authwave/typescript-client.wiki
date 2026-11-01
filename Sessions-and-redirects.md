The client needs storage for the exchange and a way to redirect the browser. Node.js has no native per-browser session global. Each request must receive its own session container.

## Starting a native session

Use `createNodeHandler()` with a `SessionStore`, `createExpressHandler()` after `express-session`, or `createNextHandler()` with a `SessionStore`. See [[Quick start guide]]. Never share a single container across visitors.

Node.js and Next.js use an opaque random session ID in an HTTP-only, SameSite=Lax cookie. Cookies are secure by default. Disable `secureCookie` only for local HTTP. The browser must retain its application cookie while visiting the provider. All application instances must share the same store.

`MemorySessionStore` is for development and loses data on restart. A production store implements:

```typescript
interface SessionStore {
  get(id: string): Promise<Record<string, unknown> | undefined>;
  set(id: string, data: Record<string, unknown>, expiresAt: number): Promise<void>;
}
```

Store and return JSON-compatible records; enforce expiration using the provided Unix timestamp in milliseconds. Protect this data: token serialization contains the client secret. Do not put serialized session data into browser cookies. Stores should serialize mutations per session when concurrent exchanges are possible.

## Supplying a container

The core contract is synchronous `get()`, `set()`, `contains()` and `remove()` with string keys:

```typescript
const session = new GlobalSessionContainer(requestSession);
const auth = new Authenticator({ clientKey, currentUriPath: requestPath, session });
```

`GlobalSessionContainer` (also exported as `SessionArrayWrapper`) wraps an explicitly supplied request-scoped record. Missing records raise `SessionNotStartedException`. It does not discover a process global or start sessions.

Storage uses `SessionData.STORE_KEY`, whose value is `Authwave\SessionData`, matching the PHP class-name key. `Authenticator.SESSION_STORE_KEY` is retained but unused, as in PHP. JSON storage is supported through `SessionData.toJSON()/fromJSON()` and `Token.toJSON()/fromJSON()`. The built-in wrapper rehydrates JSON automatically. Custom containers must return actual `SessionData` instances.

## Redirect behaviour

`RedirectHandler.redirect(uri, code = 303)` throws `RedirectSignal`. This replaces PHP's header-and-exit behavior. Adapters catch it, persist sessions and send redirects. Constructors can throw this signal while processing a return response. Do not swallow it inside application handlers.

Custom handlers may override `redirect(uri: UriLike, code = 303): void`. Production handlers should transfer control out of the request. Tests can record destinations and return normally.

Express saves sessions before both redirect and normal responses, passing errors to `next`. Node.js responds with a generic 500 on errors; Next.js propagates errors to its error handling. Adapters set `Cache-Control: no-store`. They also persist session changes when application callbacks throw. These adapters buffer the handler result; streaming responses are outside their contract.

## Building a login URI directly

`getLoginUri(token)` builds a URI without storing anything. Prefer `login()`, which stores the matching token and redirects together. A manually built URI requires storing that token for the return request.

---

See [[Development and testing]] for recording redirects.
