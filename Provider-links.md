Alongside login and logout, the client builds provider administration links. `getAdminUri()` returns a `Uri`, leaving rendering or redirection to the application.

## Administration

```typescript
const adminUri = String(auth.getAdminUri());
// In React: <a href={adminUri}>Open Authwave administration</a>
```

The URI points to `/admin/` on the configured provider. It grants no permissions: the provider performs its own authentication and authorization. Escape attribute values if rendering HTML manually.

---

See [[API reference]] for supporting classes.
