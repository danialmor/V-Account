# V-Account

Central account, identity, subscription and platform-access management for the VERTEX ecosystem.

**Status: migration workspace.** The current User Control Panel remains live in VERTEX at `admin/`. This repository is a separate development target, not a production authentication service. No live accounts, tokens, credentials, subscription records, or business data are imported.

## Intended experience

- One VERTEX account across authorized platforms, including V-Earth.
- Profile and avatar, contact information, security and session management.
- Roles (ordinary user, developer, organization administrator, ecosystem administrator) independent of plan and subscription status.
- Server-authorized per-platform access, subscription entitlements, history, and user-visible account activity.
- English-first responsive interface with RTL translation compatibility.

## Migration approach

1. Preserve an exact, pinned source snapshot of the existing User Control Panel and its relevant public frontend dependencies.
2. Keep the existing Hub as the authoritative identity and permission service. Audit its contracts and current module/tenant grants before building against it.
3. Build and verify the independent account experience using synthetic fixtures first, then a purpose-built private staging environment.
4. Only after explicit approval and tested rollback, migrate approved routes without invalidating existing sessions, changing user identities, or copying production credentials.

The source snapshot is pinned to [VERTEX commit b7ec9d289736](https://github.com/danialmor/VERTEX/tree/b7ec9d289736a72677159f7c758a7ea616053bbd). The working implementation and deployment status will be documented here as they advance.
