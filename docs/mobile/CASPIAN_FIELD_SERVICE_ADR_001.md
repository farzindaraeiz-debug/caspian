# CASPIAN FIELD SERVICE — ADR-001
Status: Accepted architecture baseline
Date: 2026-12-10

## Decision
Extend the existing CASPIAN OS V5 mobile application. Known project context identifies React Native and TypeScript, so preserve that investment. Do not introduce a parallel Flutter application. The connected GitHub repository currently exposes only a minimal README; the actual V5 mobile workspace and backend were not available for inspection. This ADR is therefore an approved implementation baseline, not a claim that production code is already implemented.

## Technology
- React Native + TypeScript; native modules for platform-sensitive capabilities.
- Production native builds (not Expo Go) to support SQLCipher and background work.
- SQLite encrypted with SQLCipher; typed repository/data-access boundary.
- Database key protected by Android Keystore or iOS Keychain; never AsyncStorage or source code.
- Encrypted media in private app storage; AES-256-GCM, SHA-256 integrity, resumable uploads.
- Durable transactional local outbox; local domain change and outbox record commit atomically.
- HTTPS REST only; mobile never connects directly to PostgreSQL.
- Android WorkManager and iOS BGTaskScheduler are opportunistic. Also sync on app launch/resume and explicit user action; do not promise fixed iOS background intervals.

## Offline target
Design for at least 72 hours after a successful bootstrap, subject to storage, battery, cached assignment data, and a valid signed offline authorization lease.

UI must distinguish:
- LOCAL_ONLY: durably saved on this device, not accepted by server.
- SUBMITTED: transmitted; server outcome not yet confirmed.
- SERVER_ACCEPTED: server committed the operation.
- REJECTED: server rejected; local evidence is retained.
- CONFLICT: reconciliation required; no silent overwrite.

## Durable operation envelope
Every mutation receives immutable operation_id UUID, request_id UUID, entity_id UUID, device_id, actor_id, tenant context, monotonically increasing per-device client_sequence, base_version where applicable, payload_schema_version, canonical payload_hash, and device-created timestamp. Retry must reuse the exact request_id and payload. The local entity mutation and outbox insertion occur in one SQLite transaction.

## Idempotency
Use at-least-once network delivery and exactly-once business effect. The server enforces a unique key on tenant + device + request_id. The idempotency ledger, domain write, audit record, and canonical response are committed in one PostgreSQL transaction. A duplicate returns the original result. Reusing a key with a different payload hash is rejected.

## Conflict policy
No global Last-Write-Wins.
- New field reports, notes, observations, and media: append-only with stable client UUIDs.
- Checklist answers: per-item version checks; preserve both sides on conflict.
- Work-order lifecycle: server state machine; offline actions are proposed transitions.
- Parts consumption: offline usage claim only; central inventory posting after validation.
- Assignment, ownership, approved engineering specifications: server-authoritative.
- Safety acceptance, release to service, financial posting, settlement, stock issue, contract changes: online authorization and server commit only.
Conflicts retain local draft and server snapshot. Resolution is explicit and audited.

## Offline authorization
Server issues a signed, scoped lease at bootstrap: tenant, actor, device, permitted action set, allowed project/work-order IDs, policy version, issue/expiry times, and signing key ID. App verifies using a pinned public key. This is a bounded offline capability, not instant revocation. Every queued operation is re-authorized on reconnect. Expired leases block new protected actions but do not erase captured evidence.

## Security
Encrypt SQLite with SQLCipher. Generate a random key on device and wrap it with OS secure storage. Encrypt sensitive media with authenticated encryption. Keep files in private app storage. Exclude secrets and sensitive app data from backups unless separately reviewed. Never log tokens, keys, customer personal data, or sensitive payloads. Logout/device revocation must not silently destroy unsent work; apply an explicit secure handover-or-wipe policy.

## Sync protocol
1. Connectivity hint plus authenticated API health check.
2. Refresh/revalidate session when possible.
3. Pull bootstrap delta and opaque server cursor.
4. Upload media with resumable sessions and checksum verification.
5. Push dependency-ordered operations in bounded batches.
6. Process per-operation accepted/duplicate/conflict/rejected/retryable outcomes.
7. Pull server changes.
8. Apply changes and cursor atomically.
9. Retain local evidence until acknowledgement and retention policy allow cleanup.
Use exponential backoff with jitter; respect Retry-After. Do not blindly retry permanent authorization or validation failures.

## Offline permissions
Allowed with cached data and valid lease: read assigned work, downloaded drawings/manuals/checklists; record field observations, start/activity timestamps, installation/repair/service reports, photos, draft checklists and measurements, customer acknowledgement as evidence, parts-used claims and expense claims as pending submissions.

Must remain pending for server validation: inventory decrement/issue/reservation/transfer, work-order closure, billable completion, manager/customer final approval, handover certificate, commissioning release, safety acceptance, permission to place elevator into service, contract/price/invoice/payment/payroll/settlement changes, technician reassignment, approved engineering changes.

The app is not an elevator safety controller and does not replace site procedures, qualified judgment, statutory inspection, or emergency safe-state procedures.

## Acceptance gates
Do not claim production readiness until physical Android and iOS tests prove: 72-hour offline use including force-stop/reboot; durable writes after process death; duplicate retry has one business effect; same key/different payload is rejected; resumable media and checksum; concurrent edits preserve both sides; tenant/object authorization; expired/revoked lease behavior; encrypted DB/media and backup/logout behavior; RTL/accessibility/low-storage behavior.
