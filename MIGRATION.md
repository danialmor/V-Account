# Migration checklist (reference archive)

The legacy directory is a source-only snapshot. **Do not deploy or execute the archived panel against production.** It is not a new account service, and legacy scripts may assume the original repository structure, Hub, storage, and network integrations.

- [x] Preserve every one of the 34 files under the original admin directory at VERTEX commit `b7ec9d289736a72677159f7c758a7ea616053bbd`.
- [x] Preserve 57 selected supporting public frontend, translator and brand files, including original vendor license notices.
- [x] Record exact source Git blob hashes and sizes in `source-manifest.json`.
- [x] Keep production VERTEX and Hub untouched; exclude production data, secrets, deployment configuration, model weights and large optional AI runtime libraries.
- [ ] Inventory all runtime dependencies, URLs, storage keys, login and Hub APIs; review legacy code and public assets prior to execution.
- [ ] Define shared VERTEX identity, stable user IDs, organization boundaries, roles, subscription entitlements and per-platform permissions.
- [ ] Build an independent, fail-closed account service and interface, with server-side authorization, session lifecycle, audit events and private storage. Use the existing Hub authority instead of introducing a conflicting identity store.
- [ ] Create synthetic integration tests (login, expiry/revocation, denied roles, isolation and rollback); do not store real credentials in source.
- [ ] Test in private staging; migrate live routes and accounts only after owner approval, reconciliation and a verified rollback plan.
- [ ] Publish a production entry point only when approved and verified.

This archive deliberately does not enable Pages or provide a production entry point. The current VERTEX control panel remains the live reference.
