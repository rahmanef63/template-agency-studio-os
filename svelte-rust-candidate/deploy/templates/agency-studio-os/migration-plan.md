# Reversible Legacy Migration Plan — Agency Studio OS (`agency-studio-os`)

- **Source Commit:** `rahmanef63/template-agency-studio-os` @ `6c55123f8bb4cf4f17f8a8c902d8f56221fa1966`
- **Schema Transition:** `13` v1 backup tables → **`16`** v2 domain tables (`3` uncovered tables preserved/migrated explicitly)
- **No-Reseed / No-Live-Mutation Rule:** Never reseed production, never overwrite legacy Convex deployments, and never run without an immutable pre-migration backup snapshot.

## 1. Exact Table Inventory
- **Legacy v1 Backup Tables (13):** `agencyProjects`, `agencyClients`, `agencyServices`, `agencyLeads`, `agencyArticles`, `agencyTeam`, `agencyComments`, `agencySubscribers`, `agencyNewsletters`, `agencyAiConfig`, `pages`, `landingSections`, `siteSettings`
- **Uncovered Domain/Feature Tables (3):** `agencyProcessSteps`, `comment_threads`, `notion_docs`

## 2. Template-Specific Integrity Rules
Historical backup v1 (13 tables) omits agencyProcessSteps, comment_threads, and notion_docs. Source commit 6c55123f carries discussion/moderation parity; preserve comment_threads parentId ancestry and enforce owner-only moderation/resolve/reorder plus tenant & unknown-token fail-closed checks.

## 3. Reversible Cutover Steps (Isolated Staging Only)
1. **Export Pre-Migration Snapshot:** Export both legacy v1 (`backup.ts` / `/v1/agency-studio-os/backup`) and full v2 (`/v1/agency-studio-os/archive`) from the target staging tenant; record exact byte size and SHA256.
2. **Offline ID Reconciliation (when importing legacy v1 exports):** Run the offline reconciliation check (`tests/contracts.test.js` / `src/lib/inspect.js`) with explicit insert-ID mapping receipts. Stop immediately if any foreign key or alias is ambiguous or unmapped.
3. **Dry-Run Validation (`POST /v1/agency-studio-os/check`):**
   - Verify `ok: true`, exact `templateId: "agency-studio-os"`, matching `compositionTenant`, zero foreign per-row `tenantId`s, and exact `review.preserved == 3` (for v1) or `0` unexpected drops (for v2).
   - Review the source for every v1 backup (including a media package) and every unmarked v2 archive. Submit `sourceReviewed: true` only after verification. A matching named tenant is still mandatory whenever present.
4. **Atomic Replace (`POST /v1/agency-studio-os/import`):**
   - Pass exact current `revision`, matching `"tenant"`, unique `requestId` (idempotent retry protection), and `"confirm": "REPLACE"`.
   - Rust backend commits atomically and stores the exact pre-import state as `checkpoint` before advancing `revision`.
5. **Post-Import Verification:**
   - Re-read `/v1/agency-studio-os/archive` and compare table counts (`16` tables) and SHA256 against expected post-migration state.
   - Verify `/v1/agency-studio-os/public` exposes zero private/draft/PII rows.

## 4. One-Step Rollback Procedure
- If any post-import check fails (before any new user writes clear the checkpoint), execute:
  ```json
  POST /v1/agency-studio-os/rollback
  { "revision": "<current_revision>", "tenant": "<tenant>", "confirm": "ROLLBACK", "requestId": "<unique-id>" }
  ```
- Re-verify `/v1/agency-studio-os/archive` SHA256 matches Step 1 byte-for-byte.
- If new writes already cleared the in-memory checkpoint, restore the immutable pre-migration v2 archive saved in Step 1 via `POST /v1/agency-studio-os/import`.
