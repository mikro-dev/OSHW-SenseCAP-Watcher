# Watcher firmware and Cloudflare push-to-talk specification

Version v.0.1-Alpha · Phase 1 · Proposed specification · 7 December 2026

Register a SenseCAP Watcher using a USB-C data cable and a desktop browser, configure Wi-Fi on the registration page, then use Talk to record and receive text. The registered Watcher has exactly two Home entries: Talk and Settings; Settings contains only Shutdown. No mobile app is required.

This is the single, self-contained specification for the Cloudflare push-to-talk version. It includes the full D1 SQL migration in Section 7, local schema validation in Section 12, and the fork-based Watcher firmware, Web Serial setup and dial-navigation specification in Section 14. The version remains `v.0.1-Alpha`.

## 1. Phase 1 scope

Build the first version with Cloudflare Workers for APIs and background handlers, D1 for device records and transcription history, R2 for private original voice files, Cloudflare Queues for internal transcription jobs, and Workers AI for speech recognition.

The Watcher uses the USB Web Serial profile in Section 14: bottom USB-C data port, signed-in browser, local Wi-Fi setup, owner approval and on-device dial confirmation. It receives a permanent eight-character hexadecimal device ID and then opens its two-item Home. The existing QR registration method remains available to other device profiles; it is not used or required by the dedicated Watcher firmware.

Marketplace listings, service registration, multiple-service enrollment, active-service selection, service invocation, RabbitMQ, device-agent queue claiming, the Go RabbitMQ bridge, and development-task dashboards are deferred. Phase 1 has no service ID, service queue, task executor or task-progress dashboard. Existing broader product and generic monitoring documents remain separate future references.

The public upload route for this phase is `POST /api/ingest`. Identify the device using its registered credentials and signed `X-Device-ID` header. The earlier `/api/ingest/<active-handled-service>` contract belongs to the deferred service-routing version and is not exposed in Phase 1. Reject that route instead of silently interpreting its suffix as a device or service.

The Go requirement is retained for portable domain validation compiled to WebAssembly. A small TypeScript Worker host provides Fetch, D1, R2, Queue and AI bindings. Verify the Go/TinyGo compiler and host interface before implementation; a native Go HTTP server cannot run unchanged in Workers. This profile needs no separately hosted Go server or broker bridge. Firmware may use the runtime appropriate to its hardware.

This is a specification and reference database schema, not a deployed application.

## 2. User experience and data flow

Inside Talk, the user sees five states: `ready`, `recording`, `uploading`, `transcribing`, and `result`. Errors show a recoverable explanation and retry option. Infrastructure names, database operations and job leases stay out of the device UI.

1. For Watcher, register and configure Wi-Fi through the desktop registration page and bottom USB-C data cable. Other device profiles may use their displayed QR.
2. On Watcher Home, rotate to Talk and single-click to enter. Hold the dial to record inside Talk; show a recording indicator and elapsed duration.
3. Release the button to stop and upload. At the 60-second limit, stop capture automatically and indicate the limit.
4. Show Uploading until the signed acceptance receipt is verified, then Transcribing.
5. Display the returned text on Talk and in the owner's web history. Rotation scrolls long text; double-click returns to Home. A mobile app is unnecessary.
6. Silence produces No speech detected. Transport failures retry the original recording safely; a terminal transcription failure offers Record again. A transcript never invokes an external action.

```text
REGISTRATION
Watcher bottom USB-C -> Desktop browser /register/watcher
                     -> Wi-Fi setup + Worker approval + dial confirmation
                     -> D1 device ID -> Home: Talk / Settings

PUSH TO TALK
Hold button -> Record PCM/WAV -> Release -> POST /api/ingest
                                             |
                                        API Worker
                                       /          \
                              R2 original       D1 accepted ingest
                                                    + durable job
                                                         |
                                                 Cloudflare Queue
                                                         |
                                               Transcription Worker
                                                 /             \
                                       Read R2 bytes       Workers AI
                                                               |
                                                     D1 text + history
                                                               |
                                      Watcher Talk / owner web page reads signed result
```

Cloudflare Queues is internal. Devices use HTTPS and never need a queue connection or cloud credentials. Text returns through a signed status endpoint. Phase 1 performs no automated business action based on the text.

## 3. Registration methods

For Watcher, use `registration_method=web_serial` and the full USB setup procedure in Section 14. QR applies only to other device profiles. Both methods use the following key/ownership rules.

1. In registration mode, the device generates and persists an Ed25519 private key plus an enrollment request UUID. Its platform origin and trusted signing root are provisioned independently of the QR.
2. The device sends `POST /v1/registration-sessions` with its public key, signed `registration_method` (`web_serial` or `qr`) and proof of possession. The Worker verifies the proof and rate limits bootstrap. It creates a random 256-bit token with Web Crypto and stores only its digest, bound request/key, and five-minute expiry in D1.
3. The Worker returns a signed registration payload containing the trusted origin, `purpose=register_device`, method, session ID, token, request UUID, key thumbprint and expiry. The Watcher verifies the payload through the USB relay and does not render a QR. A QR-profile device displays it on its own or attached screen.
4. For Watcher, the signed-in browser relays the verified session over its physically approved USB connection and presents owner approval. For QR profiles, the owner scans with a mobile camera or webcam; decode locally and never store camera images.
5. `POST /v1/registration-sessions/{id}/approve` atomically records the first owner and approval transport: `web_serial` for a USB-method session, or `mobile_app`/`webcam` for a QR-method session. Another owner gets a conflict. Repeated approval by the same owner returns the existing state.
6. The handheld obtains the signed approval, displays the intended owner, and requires physical confirmation. It signs `POST /v1/devices/register`, binding the original session, key/request and approved owner.
7. One D1 batch checks the stored approval, key, expiry and confirmation, creates the device and public-key record, and consumes the session. Generate four random bytes as exactly eight lowercase hexadecimal characters; a uniqueness collision retries the whole batch.
8. Return a signed receipt containing the permanent device ID and key ID. The device verifies and stores it. A registered-key challenge exchange can now issue a short-lived key-bound access token. No RabbitMQ queue is provisioned.

Session states are `pending`, `approved`, `consumed`, `expired`, `cancelled`. Allow only one live registration session per request UUID and one permanent device per completed request. A matching signed finalization retry returns the same device for ten minutes after consumption; later recovery requires authenticated owner authorization. A lost bootstrap response can replace an unapproved session using the same proved key/request after cancelling the old live session. Check for an already registered request first.

For Watcher, show USB permission/port/disconnect and Wi-Fi errors described in Section 14. For QR profiles, show camera denial, unavailable camera and invalid/expired QR. Both methods show conflicting owner approval and device rejection explicitly. Expired or cancelled sessions require a fresh token. QR secrets cannot contain private keys or access tokens and cannot enter URL query/path logs. For QR links, verify the origin before opening and submit secrets in a protected request body. The Watcher display provides physical setup/owner confirmation. A QR-profile device without a suitable display must add one or declare QR registration unsupported.

## 4. Audio capture and upload contract

| Property | Phase 1 requirement |
|---|---|
| Capture | Hold to record; release to upload |
| Format | Signed 16-bit little-endian PCM, mono, 16,000 Hz |
| Container | Raw PCM or uncompressed RIFF/WAVE carrying that PCM |
| Duration | 100 milliseconds through 60 seconds |
| Maximum request | 2 MiB, enforced on actual received bytes, including chunked bodies |
| Endpoint | `POST /api/ingest` |
| Idempotency | Persistent device-generated `utterance_id`, reused on retries |
| Local spool | Watcher targets two maximum-duration recordings under its measured storage budget; other profiles may target five. Preserve UUID, digest and original bytes |
| Full spool | Block another recording with a clear user message; never discard silently |

The upload includes `Authorization: Bearer <key-bound-device-token>`, `X-Device-ID`, fresh `X-Request-ID`, `Idempotency-Key` containing the utterance UUID, `Content-Type`, `Content-Digest`, `Signature-Input` and `Signature`. Raw PCM also includes `X-Audio-Format: pcm_s16le`, `X-Sample-Rate: 16000` and `X-Channels: 1`. Do not send service IDs or route revisions in this phase.

Sign the public request URI, required headers and exact body digest with RFC 9421. Verify device/key ownership, token binding, signature, fresh nonce, actual format, size and duration. Read identity from verified credentials, not from the header alone. Use a fresh nonce/signature per upload attempt and keep the same utterance UUID and audio fingerprint.

| Outcome | Response |
|---|---|
| Accepted and durable | Signed `202` with ingest ID and status URL |
| Retry of the same accepted recording | Existing ingest/status; no second transcription job |
| Same utterance UUID with changed bytes or format | `409 IDEMPOTENCY_CONFLICT` |
| Replayed signature nonce | `409 REPLAY_DETECTED` |
| Invalid credentials/signature | `401` |
| Authenticated identity differs from device header | `403 DEVICE_ID_MISMATCH` |
| Unsupported format | `415` |
| Audio exceeds maximum size | `413` |
| Invalid audio/container/duration | `422` |
| Rate limit | `429` with retry guidance |
| Database or storage unavailable | Retryable `503`; retain local audio |

```json
{
  "ingest_id": "ing_example",
  "device_id": "9f02ab7c",
  "utterance_id": "9e6bbdb3-0a4e-4f40-b005-a90f5e6b9313",
  "status": "accepted",
  "audio_sha256": "<SHA-256 of original bytes>",
  "request_id": "<this HTTP attempt UUID>",
  "request_nonce": "<this attempt's signed nonce>",
  "status_url": "/api/ingests/ing_example"
}
```

The receipt is signed by the platform and bound to the request. It confirms durable storage and a persisted transcription job; it does not mean transcription has finished. Watcher uploads directly over Wi-Fi after USB setup. BLE relay is reserved for other device profiles and is not part of this Watcher build.

## 5. Durable ingestion and private R2 audio

Record every request reaching the Worker in `ingest_attempts`, including rejected requests with a nullable verified device. If D1 cannot record the attempt, return `503` and use redacted edge telemetry for that outage. Requests blocked before the Worker are edge events, not D1 ingest records.

Create or recover one `uploading` ingest for `(device_id, utterance_id)`, with immutable metadata and an upload lease/fence. Use a deterministic R2 key derived from the device, ingest ID and audio digest, for example `voice/v.0.1-Alpha/9f02ab7c/<ingest-id>/<sha256>/original.wav`. Use `.pcm` for raw audio.

Store exact bytes in private R2 using conditional creation and the computed SHA-256 checksum. On an existing key, verify the stored object belongs to the same ingest and matches digest/length. Retain bucket, object key, R2 version metadata, ETag, digest, content type, size and retention date in D1. ETag is not the file's SHA-256.

After R2 succeeds, one atomic D1 batch rechecks the device/key, upload lease/fence and stored original-object reference, marks acceptance, and inserts one durable transcription job. Return signed `202` only after both R2 persistence and that D1 commit succeed. There is no distributed transaction between D1 and R2.

Publish the job ID to Cloudflare Queues after commit. A scheduled reconciler recovers missed publication from D1. `waitUntil()` may speed dispatch but is not the only place work is recorded. A lost response is recovered through the same utterance UUID.

R2 success followed by D1 failure leaves staged data, not an accepted recording. Reconcile abandoned uploads with a safety window and a primary D1 reference/lease check before deletion. Missing accepted objects produce a visible storage error, not fabricated text.

R2 does not provide the original profile's S3 bucket-versioning contract. Its `version` metadata is not a way to retrieve an overwritten historical object. Preserve immutable unique keys, conditional creation and explicit digests. Keep original audio unchanged; any normalized WAV has a separate derivative key.

## 6. Transcription and result retrieval

Use `ptt-stt-<env>` and a dead-letter queue for internal notifications. Messages contain `schema_version`, `job_id` and `ingest_id`, never audio, transcript text or credentials. D1 is authoritative for whether a job is due, leased or complete.

The Queue consumer reloads D1 state, acquires a conditional lease and increments a fencing token. It reads the exact R2 object and verifies the digest. Convert raw PCM to a WAV derivative if required by the speech engine, preserving the original PCM.

Proposed provider: Workers AI `@cf/openai/whisper-large-v3-turbo` with `task=transcribe`. Its documented schema accepts base64 audio or a body/content-type object and returns top-level `text` with optional transcription metadata. Validate the chosen adapter against the pinned model input/output schema and actual 16 kHz recordings. Inference runs in Workers AI; the Go/Wasm module does not run the speech model.

Allow at most five inference attempts within 15 minutes of acceptance, with a proposed 120-second timeout per call, exponential backoff and jitter. Persist attempt count, engine/version, provider request ID, timestamps and error class. Invalid audio is terminal. A timed-out inference may have completed remotely, so another call can occur; D1 still allows only one final transcript. Bound transcript content to 256 KiB and fail visibly on unsupported oversized output instead of silently cutting the text.

On completion, one guarded D1 batch verifies the current job lease/fence, inserts the terminal transcription result, updates the ingest and completes the job. Only then acknowledge the queue message. Duplicates and out-of-order messages reload the saved state; stale workers cannot overwrite results. Durable rescheduling also permits acknowledgment because the reconciler owns the next attempt.

`GET /api/ingests/{ingest_id}` returns signed status only to the registered device or its owner. Poll after acceptance with a server-suggested delay, initially two seconds, backing off to ten seconds with jitter; respect `Retry-After`, stop on terminal status, and resume after reconnect. A signed `request_id`/fresh challenge binds status responses so an old status cannot masquerade as a fresh response.

```json
{
  "ingest_id": "ing_example",
  "device_id": "9f02ab7c",
  "status": "completed",
  "text": "The water pressure is normal.",
  "language": "en",
  "completed_at": "2026-12-07T03:00:00Z"
}
```

Terminal outcomes are `completed`, `no_speech`, `failed`, or `expired` after retention. The Watcher Talk screen displays text or the appropriate user message; it does not execute the transcript. `GET /api/devices/{device_id}/transcriptions` provides owner/device-authorized, cursor-paginated history. It returns status, timestamps, bounded text and error codes, with private audio access controlled separately.

## 7. D1 schema and transaction rules

The complete D1 migration is included below in this section. It covers this push-to-talk phase and a fresh database: 14 tables, their indexes and integrity triggers, and the `transcription_history` view. The table inventory and transaction rules explain how the Worker must use it.

| Table | Stored data and constraints |
|---|---|
| `accounts` | Authenticated owner identity subject and display metadata |
| `devices` | Permanent eight-hex ID, owner, original registration request, lifecycle and hardware metadata |
| `device_keys` | Immutable Ed25519 public keys, key thumbprint, verification and revocation times |
| `registration_sessions` | Token digest, immutable method/key/request binding, optional owner, USB/mobile/webcam approval channel, expiry and confirmation |
| `auth_challenges` | Expiring one-use registered-key challenges |
| `request_nonces` | Unique key/nonce digest and expiry for replay prevention |
| `ingest_attempts` | Every handled HTTP attempt, verified identity when available and outcome/error |
| `ingests` | Unique device/utterance, immutable audio metadata, status and upload lease/fence |
| `audio_objects` | Exact original/derivative R2 key, digest, version metadata, size and deletion state |
| `transcription_attempts` | Bounded per-ingest inference attempts, model, timestamps, fence and error metadata |
| `transcription_results` | One terminal text/no-speech/failure result per ingest, with content purge metadata |
| `transcription_jobs` | One durable STT job per ingest, publication/due time, lease/fence and retry state |
| `audit_events` | Content-free registration, key, device and recovery changes |
| `mutation_guards` | Assertions that make a failed business precondition roll back an entire batch |
| `transcription_history` | View joining the accepted ingest, original audio reference and final transcript |

Store timestamps as UTC Unix milliseconds in `INTEGER`; IDs as `TEXT`; public keys as `BLOB`; digests as normalized lowercase hexadecimal `TEXT`. Never store private keys, bearer tokens or audio bytes in D1. Use prepared parameters, foreign keys and explicit owner/device authorization on every query. D1 does not provide PostgreSQL RLS.

D1 `batch()` runs prepared statements sequentially in one transaction and rolls back on SQL failure. Do not send transaction-control `BEGIN`, `COMMIT` or `ROLLBACK` through the Worker binding. PostgreSQL row locks, `SKIP LOCKED`, `pgx` and PL/pgSQL are not available here.

A zero-row conditional update does not abort later statements. For dependent mutations, insert a temporary `mutation_guards` row with `ok=CASE WHEN <all current preconditions> THEN 1 ELSE 0 END`, then perform writes and delete the guard in the same batch. `CHECK(ok=1)` converts a failed condition into a transaction failure. Registration finalization, ingest acceptance/job creation and result/job completion must each use one guarded batch.

Use primary D1 queries for security decisions and revalidate inside the writing batch. Leave these on the default D1 binding for Phase 1. Replicated history reads may use Sessions bookmarks later; a stale replica must never approve credentials or ingestion. Every lease claim increments a fence, and every completion checks that fence, lease owner and expiry.

Index device history by `(device_id, created_at, ingest_id)`, due jobs by `(state, next_attempt_at)` and cleanup by expiry. Use small bounded batches and cursor pagination. Keep one D1 database per environment for the first release; plan capacity before its documented 10 GB paid database limit.

### Complete D1 SQL migration

This SQL block is the canonical schema source for this specification. Copy the entire block into `db/d1/migrations/0001_initial.sql` when implementing the project. Apply it to an empty D1 database using the project's migration process. Subsequent changes require a new versioned migration; this initial migration is not safe to rerun against populated tables.

D1 keeps foreign keys enabled and manages transaction boundaries. Do not add top-level `BEGIN`, `COMMIT` or `ROLLBACK` statements. The `BEGIN ... END` bodies inside `CREATE TRIGGER` are SQLite trigger syntax and must remain. Worker authentication, signature verification, expiry checks and guarded batches remain required alongside the database constraints.

```sql
-- Cloudflare push-to-talk / Phase 1 / v.0.1-Alpha / 7 December 2026
-- Initial reference migration for an empty D1 database.
-- D1 enforces foreign keys and manages transaction boundaries for batch().
-- Worker authentication, signatures, expiry and atomic business guards are required.
-- No marketplace, service-routing, RabbitMQ or development-monitor tables.


CREATE TABLE accounts (
  account_id TEXT PRIMARY KEY,
  identity_subject TEXT NOT NULL UNIQUE,
  display_name TEXT NOT NULL,
  created_at INTEGER NOT NULL
);

CREATE TABLE devices (
  device_id TEXT PRIMARY KEY CHECK(length(device_id)=8 AND device_id NOT GLOB '*[^0-9a-f]*'),
  owner_account_id TEXT NOT NULL REFERENCES accounts(account_id),
  registration_request_id TEXT NOT NULL UNIQUE,
  status TEXT NOT NULL DEFAULT 'active' CHECK(status IN ('active','suspended','retired')),
  model TEXT,
  firmware_version TEXT,
  created_at INTEGER NOT NULL,
  retired_at INTEGER,
  CHECK((status='retired')=(retired_at IS NOT NULL))
);
CREATE INDEX devices_owner ON devices(owner_account_id, created_at, device_id);

CREATE TABLE device_keys (
  key_id TEXT PRIMARY KEY,
  device_id TEXT NOT NULL REFERENCES devices(device_id),
  public_key BLOB NOT NULL CHECK(length(public_key)=32),
  thumbprint TEXT NOT NULL UNIQUE CHECK(length(thumbprint)=64 AND thumbprint NOT GLOB '*[^0-9a-f]*'),
  algorithm TEXT NOT NULL DEFAULT 'Ed25519' CHECK(algorithm='Ed25519'),
  verified_at INTEGER NOT NULL,
  expires_at INTEGER,
  revoked_at INTEGER,
  CHECK(expires_at IS NULL OR expires_at>verified_at),
  UNIQUE(key_id,device_id)
);
CREATE INDEX device_keys_device ON device_keys(device_id, revoked_at);

CREATE TABLE registration_sessions (
  session_id TEXT PRIMARY KEY,
  request_id TEXT NOT NULL,
  purpose TEXT NOT NULL DEFAULT 'register_device' CHECK(purpose='register_device'),
  registration_method TEXT NOT NULL DEFAULT 'qr' CHECK(registration_method IN ('qr','web_serial')),
  token_hash TEXT NOT NULL UNIQUE CHECK(length(token_hash)=64 AND token_hash NOT GLOB '*[^0-9a-f]*'),
  request_public_key BLOB NOT NULL CHECK(length(request_public_key)=32),
  request_key_thumbprint TEXT NOT NULL CHECK(length(request_key_thumbprint)=64 AND request_key_thumbprint NOT GLOB '*[^0-9a-f]*'),
  owner_account_id TEXT REFERENCES accounts(account_id),
  scan_channel TEXT CHECK(scan_channel IN ('mobile_app','webcam','web_serial')),
  status TEXT NOT NULL DEFAULT 'pending' CHECK(status IN ('pending','approved','consumed','expired','cancelled')),
  created_at INTEGER NOT NULL,
  expires_at INTEGER NOT NULL CHECK(expires_at>created_at),
  owner_approved_at INTEGER,
  device_confirmed_at INTEGER,
  consumed_at INTEGER,
  registered_device_id TEXT REFERENCES devices(device_id),
  CHECK((owner_account_id IS NULL AND scan_channel IS NULL AND owner_approved_at IS NULL) OR
        (owner_account_id IS NOT NULL AND scan_channel IS NOT NULL AND owner_approved_at IS NOT NULL)),
  CHECK(owner_account_id IS NULL OR
        (registration_method='web_serial' AND scan_channel='web_serial') OR
        (registration_method='qr' AND scan_channel IN ('mobile_app','webcam'))),
  CHECK(status<>'pending' OR owner_account_id IS NULL),
  CHECK(status NOT IN ('approved','consumed') OR owner_account_id IS NOT NULL),
  CHECK((status='consumed' AND consumed_at IS NOT NULL AND device_confirmed_at IS NOT NULL AND registered_device_id IS NOT NULL) OR
        (status<>'consumed' AND consumed_at IS NULL AND device_confirmed_at IS NULL AND registered_device_id IS NULL)),
  CHECK(owner_approved_at IS NULL OR (owner_approved_at>=created_at AND owner_approved_at<expires_at)),
  CHECK(device_confirmed_at IS NULL OR (device_confirmed_at>=owner_approved_at AND device_confirmed_at<expires_at)),
  CHECK(consumed_at IS NULL OR (consumed_at>=device_confirmed_at AND consumed_at<expires_at))
);
CREATE UNIQUE INDEX registration_one_live ON registration_sessions(request_id) WHERE status IN ('pending','approved');
CREATE UNIQUE INDEX registration_one_consumed ON registration_sessions(request_id) WHERE status='consumed';
CREATE INDEX registration_expiry ON registration_sessions(status, expires_at);

CREATE TABLE auth_challenges (
  challenge_id TEXT PRIMARY KEY,
  key_id TEXT NOT NULL REFERENCES device_keys(key_id),
  purpose TEXT NOT NULL,
  challenge_hash TEXT NOT NULL UNIQUE CHECK(length(challenge_hash)=64 AND challenge_hash NOT GLOB '*[^0-9a-f]*'),
  created_at INTEGER NOT NULL,
  expires_at INTEGER NOT NULL CHECK(expires_at>created_at),
  consumed_at INTEGER
);
CREATE INDEX challenges_expiry ON auth_challenges(expires_at);

CREATE TABLE request_nonces (
  key_id TEXT NOT NULL REFERENCES device_keys(key_id),
  nonce_hash TEXT NOT NULL CHECK(length(nonce_hash)=64 AND nonce_hash NOT GLOB '*[^0-9a-f]*'),
  purpose TEXT NOT NULL,
  observed_at INTEGER NOT NULL,
  expires_at INTEGER NOT NULL CHECK(expires_at>observed_at),
  PRIMARY KEY(key_id,nonce_hash)
);
CREATE INDEX nonces_expiry ON request_nonces(expires_at);

CREATE TABLE ingests (
  ingest_id TEXT PRIMARY KEY,
  device_id TEXT NOT NULL REFERENCES devices(device_id),
  utterance_id TEXT NOT NULL,
  device_sequence INTEGER NOT NULL CHECK(device_sequence>=0),
  key_id TEXT NOT NULL,
  request_fingerprint TEXT NOT NULL CHECK(length(request_fingerprint)=64 AND request_fingerprint NOT GLOB '*[^0-9a-f]*'),
  audio_sha256 TEXT NOT NULL CHECK(length(audio_sha256)=64 AND audio_sha256 NOT GLOB '*[^0-9a-f]*'),
  byte_count INTEGER NOT NULL CHECK(byte_count BETWEEN 1 AND 2097152),
  format TEXT NOT NULL CHECK(format IN ('pcm_s16le','wav_pcm_s16le')),
  sample_rate INTEGER NOT NULL DEFAULT 16000 CHECK(sample_rate=16000),
  channels INTEGER NOT NULL DEFAULT 1 CHECK(channels=1),
  duration_ms INTEGER NOT NULL CHECK(duration_ms BETWEEN 100 AND 60000),
  status TEXT NOT NULL CHECK(status IN ('uploading','accepted','transcribing','completed','no_speech','failed','rejected','expired')),
  original_object_id TEXT,
  upload_lease_owner TEXT,
  upload_lease_until INTEGER,
  upload_fence INTEGER NOT NULL DEFAULT 0 CHECK(upload_fence>=0),
  created_at INTEGER NOT NULL,
  accepted_at INTEGER,
  completed_at INTEGER,
  content_expires_at INTEGER NOT NULL,
  error_code TEXT,
  UNIQUE(device_id,utterance_id),
  UNIQUE(ingest_id,device_id),
  FOREIGN KEY(key_id,device_id) REFERENCES device_keys(key_id,device_id),
  FOREIGN KEY(original_object_id,ingest_id) REFERENCES audio_objects(object_id,ingest_id),
  CHECK((upload_lease_owner IS NULL)=(upload_lease_until IS NULL)),
  CHECK(status NOT IN ('accepted','transcribing','completed','no_speech') OR (accepted_at IS NOT NULL AND original_object_id IS NOT NULL)),
  CHECK(accepted_at IS NULL OR original_object_id IS NOT NULL),
  CHECK(status NOT IN ('uploading','rejected') OR accepted_at IS NULL)
);
CREATE INDEX ingests_device_history ON ingests(device_id, created_at, ingest_id);
CREATE INDEX ingests_recovery ON ingests(status, upload_lease_until);
CREATE INDEX ingests_retention ON ingests(content_expires_at);

CREATE TABLE ingest_attempts (
  attempt_id TEXT PRIMARY KEY,
  request_id TEXT NOT NULL,
  claimed_device_id TEXT,
  verified_device_id TEXT REFERENCES devices(device_id),
  verified_key_id TEXT,
  ingest_id TEXT REFERENCES ingests(ingest_id),
  received_at INTEGER NOT NULL,
  finished_at INTEGER,
  outcome TEXT NOT NULL CHECK(outcome IN ('received','accepted','retry','rejected','error')),
  error_code TEXT,
  FOREIGN KEY(verified_key_id,verified_device_id) REFERENCES device_keys(key_id,device_id),
  CHECK(verified_key_id IS NULL OR verified_device_id IS NOT NULL)
);
CREATE INDEX attempts_ingest ON ingest_attempts(ingest_id, received_at);
CREATE INDEX attempts_received ON ingest_attempts(received_at);

CREATE TABLE audio_objects (
  object_id TEXT PRIMARY KEY,
  ingest_id TEXT NOT NULL REFERENCES ingests(ingest_id),
  kind TEXT NOT NULL CHECK(kind IN ('original','normalized')),
  bucket TEXT NOT NULL,
  object_key TEXT NOT NULL,
  r2_version TEXT,
  etag TEXT,
  sha256 TEXT NOT NULL CHECK(length(sha256)=64 AND sha256 NOT GLOB '*[^0-9a-f]*'),
  byte_count INTEGER NOT NULL CHECK(byte_count>0),
  content_type TEXT NOT NULL,
  status TEXT NOT NULL CHECK(status IN ('stored','delete_pending','deleted','missing')),
  stored_at INTEGER NOT NULL,
  expires_at INTEGER NOT NULL CHECK(expires_at>stored_at),
  deleted_at INTEGER,
  UNIQUE(bucket,object_key),
  UNIQUE(object_id,ingest_id),
  CHECK((status='deleted')=(deleted_at IS NOT NULL))
);
CREATE UNIQUE INDEX audio_one_original ON audio_objects(ingest_id) WHERE kind='original';
CREATE INDEX audio_retention ON audio_objects(status, expires_at);

CREATE TABLE transcription_attempts (
  attempt_id TEXT PRIMARY KEY,
  ingest_id TEXT NOT NULL REFERENCES ingests(ingest_id),
  attempt_no INTEGER NOT NULL CHECK(attempt_no BETWEEN 1 AND 5),
  job_fence INTEGER NOT NULL CHECK(job_fence>0),
  engine TEXT NOT NULL,
  engine_version TEXT NOT NULL,
  provider_request_id TEXT,
  started_at INTEGER NOT NULL,
  finished_at INTEGER,
  outcome TEXT NOT NULL CHECK(outcome IN ('running','completed','no_speech','retryable_error','failed','uncertain')),
  error_code TEXT,
  UNIQUE(ingest_id,attempt_no)
);

CREATE TABLE transcription_results (
  ingest_id TEXT PRIMARY KEY REFERENCES ingests(ingest_id),
  status TEXT NOT NULL CHECK(status IN ('completed','no_speech','failed')),
  text TEXT,
  language TEXT,
  engine TEXT NOT NULL,
  engine_version TEXT NOT NULL,
  completed_at INTEGER NOT NULL,
  error_code TEXT,
  purged_at INTEGER,
  CHECK(text IS NULL OR length(CAST(text AS BLOB))<=262144),
  CHECK(status<>'completed' OR purged_at IS NOT NULL OR length(trim(coalesce(text,'')))>0),
  CHECK(status='completed' OR text IS NULL),
  CHECK(purged_at IS NULL OR text IS NULL)
);

CREATE TABLE transcription_jobs (
  job_id TEXT PRIMARY KEY,
  ingest_id TEXT NOT NULL UNIQUE REFERENCES ingests(ingest_id),
  state TEXT NOT NULL CHECK(state IN ('pending','leased','done','cancelled','dead')),
  attempts INTEGER NOT NULL DEFAULT 0 CHECK(attempts BETWEEN 0 AND 5),
  next_attempt_at INTEGER NOT NULL,
  lease_owner TEXT,
  lease_until INTEGER,
  fence INTEGER NOT NULL DEFAULT 0 CHECK(fence>=0),
  last_enqueued_at INTEGER,
  created_at INTEGER NOT NULL,
  expires_at INTEGER NOT NULL CHECK(expires_at>created_at),
  completed_at INTEGER,
  error_code TEXT,
  CHECK((state='leased' AND lease_owner IS NOT NULL AND lease_until IS NOT NULL) OR
        (state<>'leased' AND lease_owner IS NULL AND lease_until IS NULL))
);
CREATE INDEX jobs_due ON transcription_jobs(state,next_attempt_at);
CREATE INDEX jobs_leases ON transcription_jobs(state,lease_until);

CREATE TABLE audit_events (
  audit_id TEXT PRIMARY KEY,
  actor_type TEXT NOT NULL,
  actor_id TEXT,
  action TEXT NOT NULL,
  entity_type TEXT NOT NULL,
  entity_id TEXT NOT NULL,
  request_id TEXT,
  metadata_json TEXT CHECK(metadata_json IS NULL OR json_valid(metadata_json)),
  created_at INTEGER NOT NULL
);
CREATE INDEX audit_entity ON audit_events(entity_type, entity_id, created_at);

CREATE TABLE mutation_guards (
  operation_id TEXT PRIMARY KEY,
  ok INTEGER NOT NULL CHECK(ok=1)
);

CREATE TRIGGER devices_immutable BEFORE UPDATE OF device_id, registration_request_id ON devices
WHEN NEW.device_id IS NOT OLD.device_id OR NEW.registration_request_id IS NOT OLD.registration_request_id
BEGIN SELECT RAISE(ABORT,'device_identity_immutable'); END;

CREATE TRIGGER devices_keep_identity BEFORE DELETE ON devices
BEGIN SELECT RAISE(ABORT,'retire_device_keep_identity_tombstone'); END;

CREATE TRIGGER keys_immutable BEFORE UPDATE OF key_id,device_id,public_key,thumbprint ON device_keys
WHEN NEW.key_id IS NOT OLD.key_id OR NEW.device_id IS NOT OLD.device_id OR
     NEW.public_key IS NOT OLD.public_key OR NEW.thumbprint IS NOT OLD.thumbprint
BEGIN SELECT RAISE(ABORT,'device_key_immutable'); END;

CREATE TRIGGER registration_immutable BEFORE UPDATE ON registration_sessions
WHEN NEW.registration_method IS NOT OLD.registration_method OR
     NEW.request_id IS NOT OLD.request_id OR NEW.token_hash IS NOT OLD.token_hash OR
     NEW.request_public_key IS NOT OLD.request_public_key OR NEW.request_key_thumbprint IS NOT OLD.request_key_thumbprint OR
     (OLD.owner_account_id IS NOT NULL AND NEW.owner_account_id IS NOT OLD.owner_account_id) OR
     (OLD.status IN ('consumed','expired','cancelled') AND NEW.status IS NOT OLD.status)
BEGIN SELECT RAISE(ABORT,'registration_binding_immutable'); END;

CREATE TRIGGER registration_no_second_identity BEFORE INSERT ON registration_sessions
WHEN EXISTS(SELECT 1 FROM devices WHERE registration_request_id=NEW.request_id)
BEGIN SELECT RAISE(ABORT,'registration_request_already_registered'); END;

CREATE TRIGGER registration_consumption_matches BEFORE UPDATE ON registration_sessions
WHEN NEW.status='consumed' AND NOT EXISTS(
  SELECT 1 FROM devices d JOIN device_keys k ON k.device_id=d.device_id
  WHERE d.device_id=NEW.registered_device_id AND d.registration_request_id=NEW.request_id
    AND d.owner_account_id=NEW.owner_account_id AND k.thumbprint=NEW.request_key_thumbprint
    AND k.public_key=NEW.request_public_key)
BEGIN SELECT RAISE(ABORT,'registration_device_binding_mismatch'); END;

CREATE TRIGGER ingests_immutable BEFORE UPDATE ON ingests
WHEN NEW.ingest_id IS NOT OLD.ingest_id OR NEW.device_id IS NOT OLD.device_id OR NEW.utterance_id IS NOT OLD.utterance_id OR
     NEW.key_id IS NOT OLD.key_id OR
     NEW.request_fingerprint IS NOT OLD.request_fingerprint OR NEW.audio_sha256 IS NOT OLD.audio_sha256 OR
     NEW.byte_count IS NOT OLD.byte_count OR NEW.format IS NOT OLD.format OR NEW.duration_ms IS NOT OLD.duration_ms OR
     NEW.device_sequence IS NOT OLD.device_sequence OR
     (OLD.accepted_at IS NOT NULL AND (NEW.accepted_at IS NOT OLD.accepted_at OR NEW.original_object_id IS NOT OLD.original_object_id))
BEGIN SELECT RAISE(ABORT,'ingest_identity_immutable'); END;

CREATE TRIGGER ingest_original_matches BEFORE UPDATE OF original_object_id ON ingests
WHEN NEW.original_object_id IS NOT NULL AND NOT EXISTS(
  SELECT 1 FROM audio_objects a WHERE a.object_id=NEW.original_object_id AND a.ingest_id=NEW.ingest_id
    AND a.kind='original' AND a.sha256=NEW.audio_sha256 AND a.byte_count=NEW.byte_count AND a.status='stored')
BEGIN SELECT RAISE(ABORT,'original_audio_mismatch'); END;

CREATE TRIGGER audio_immutable BEFORE UPDATE OF ingest_id,kind,bucket,object_key,sha256,byte_count ON audio_objects
WHEN NEW.ingest_id IS NOT OLD.ingest_id OR NEW.kind IS NOT OLD.kind OR NEW.bucket IS NOT OLD.bucket OR
     NEW.object_key IS NOT OLD.object_key OR NEW.sha256 IS NOT OLD.sha256 OR NEW.byte_count IS NOT OLD.byte_count
BEGIN SELECT RAISE(ABORT,'audio_identity_immutable'); END;

CREATE TRIGGER transcript_immutable BEFORE UPDATE ON transcription_results
WHEN NEW.ingest_id IS NOT OLD.ingest_id OR NEW.status IS NOT OLD.status OR
     NEW.language IS NOT OLD.language OR NEW.engine IS NOT OLD.engine OR
     NEW.engine_version IS NOT OLD.engine_version OR NEW.completed_at IS NOT OLD.completed_at OR
     (NEW.text IS NOT OLD.text AND NOT(NEW.text IS NULL AND NEW.purged_at IS NOT NULL)) OR
     (OLD.purged_at IS NOT NULL AND NEW.purged_at IS NULL)
BEGIN SELECT RAISE(ABORT,'terminal_transcript_immutable'); END;

CREATE VIEW transcription_history AS
SELECT i.ingest_id,i.device_id,i.utterance_id,i.created_at,i.accepted_at,
       i.status AS ingest_status,a.bucket,a.object_key,a.sha256 AS audio_sha256,
       a.status AS audio_status,t.status AS transcription_status,t.text,t.language,
       t.completed_at,t.purged_at
FROM ingests i
LEFT JOIN audio_objects a ON a.object_id=i.original_object_id AND a.ingest_id=i.ingest_id
LEFT JOIN transcription_results t ON t.ingest_id=i.ingest_id
WHERE i.accepted_at IS NOT NULL;
```

## 8. Security and retention

Use TLS, registered Ed25519 device signatures, key-bound short-lived access tokens, fresh nonces and signed platform responses. RFC 9421 and maintained JOSE/JCS implementations define canonicalization; do not invent a signing format. Verify the public URI and exact body before request rewriting, and do not trust client-supplied forwarded-origin headers.

Keep the offline platform trust root outside Workers. Deploy online signing keys through secret bindings or a managed signer. Publish the root-signed verification manifest at `/.well-known/ptt-signing-keys`; retain public-key history for rotation. Device key rotation and owner-authorized recovery preserve the original device ID. Retired IDs remain tombstones and cannot be reassigned.

Browser owner sessions use secure HttpOnly cookies, CSRF protection and explicit authorization. Rate-limit registration bootstrap, approvals, setup capabilities, token issuance, ingestion, polling and AI usage. Log identifiers and error codes, excluding audio, text, registration secrets and credentials.

R2 is private: no public bucket or `r2.dev` URL for original recordings. Use managed encryption at rest and TLS. AWS KMS/SSE-KMS configuration is not assumed to transfer to R2. Authenticated playback, if included, streams through the API with range/size controls and `Cache-Control: private, no-store`.

Proposed retention: original audio and derivatives for 30 days; transcript content for 90 days. Persist absolute deadlines. Cancel/fence jobs before deleting audio they need. Delete and confirm R2 object absence, then record a tombstone. Purge transcript text while retaining content-free device/utterance/digest records so retries cannot create a new transcription after expiry. Backup retention must be documented separately and included in deletion policy.

## 9. Recovery and reliability

| Failure | Required behavior |
|---|---|
| Handheld or phone powers off | Resume from persisted device key/ID and spooled audio/utterance UUID |
| Registration receipt is lost | Idempotently return the same registered identity |
| Worker exits during upload | Recover using the upload fingerprint, lease and existing conditional R2 object |
| R2 stores audio but D1 acceptance fails | No acceptance receipt; retry/reconcile staged audio |
| D1 commits but queue publication fails | Reconciler republishes the persisted transcription job |
| Duplicate queue delivery | Reload D1; claim only eligible work; completed results are reused |
| Inference times out | Record the uncertain attempt and apply the bounded retry policy |
| Old worker completes after a newer lease | Reject its commit with a fence check |
| D1 or R2 is unavailable | Return retry guidance; retain audio in the bounded device spool |
| Device disconnects while transcribing | Continue the durable job; device fetches its result after reconnect |
| Queue notification expires or dead-letters | Recover eligible work from D1 without extending its deadline |

Run a scheduled reconciler for due/unpublished jobs, expired leases, abandoned upload cleanup and retention. It performs bounded indexed scans and never uses process memory as the recovery source.

D1 Time Travel is plan-dependent point-in-time recovery. It does not restore R2 bytes or rewind device state. Pause ingestion and consumers before a restore, retain an external identity/security/deduplication journal, reconcile R2 objects and outstanding jobs, then resume. Do not reuse a device ID or accept a revoked key because an older snapshot lacked its tombstone. A restore may require repeat inference, but must not erase already issued identity mappings or create duplicate logical ingests. Test this in staging.

This section describes product recovery. Development-task monitoring, Claude workflow supervision and pause/resume dashboards are outside the Phase 1 deliverable.

## 10. API and project layout

| Method and route | Purpose |
|---|---|
| `GET /register/watcher` | Owner browser page for USB Web Serial registration and Wi-Fi setup |
| `POST /v1/registration-sessions` | Device requests its signed USB or QR registration payload |
| `POST /v1/registration-sessions/{id}/approve` | Signed-in owner approves the session using its bound USB or QR transport |
| `GET /v1/registration-sessions/{id}` | Bound device or approved owner reads signed status |
| `POST /v1/registration-sessions/{id}/cancel` | Authorized device/owner cancels an unconsumed session |
| `POST /v1/devices/register` | Device confirms owner and creates/recovers permanent identity |
| `POST /api/auth/challenges` | Issue an expiring registered-key challenge |
| `POST /api/auth/token` | Verify proof and issue a key-bound token |
| `POST /api/devices/{id}/keys` | Owner-authorized device key rotation/recovery |
| `POST /api/devices/{id}/setup-capabilities` | Current owner obtains a short-lived, session-bound permission for USB Wi-Fi setup |
| `POST /api/ingest` | Upload the signed original PCM/WAV recording |
| `GET /api/ingests/{ingest_id}` | Read signed acceptance/transcription status |
| `GET /api/devices/{device_id}/transcriptions` | Read authorized paginated transcript history |
| `GET /.well-known/ptt-signing-keys` | Obtain the trusted platform signing-key manifest |

```text
backend/
  workers/api/          # Registration, auth, ingestion, status/history
  workers/transcribe/   # Queue consumer and scheduled recovery
  domain/               # Portable Go validation and Wasm interface
  wrangler.api.jsonc
  wrangler.transcribe.jsonc
devices/
  common/
  esp32/
  unihiker/
  seeed-watcher/
mobile/
  src/                  # Other device profiles; not required for Watcher
  ble/                  # Other device profiles; disabled on Watcher
  tests/
docs/
  specs/
  protocols/
  screenshots/
db/
  d1/migrations/
  d1/queries/
```

All firmware targets share the identity, audio and signed API contracts. Document the exact board/model, display, microphone, button mapping, secure storage and upload path. Do not assume every ESP32, UNIHIKER or Seeed Studio Watcher variant supports the same radios or capture format. Firmware upgrades preserve identity. BLE uses authenticated pairing with verified device key binding; Just Works alone is insufficient for MITM protection.

## 11. Deployment bindings and operating limits

| Binding | API Worker | Transcription Worker |
|---|---|---|
| `DB` | D1 device/ingest/history records | Same environment's D1 database |
| `VOICE` | Private R2 original uploads | Read original and write identified derivatives |
| `STT_QUEUE` | Producer | Consumer/producer for eligible retries |
| `AI` | Not required | Workers AI provider |
| `PLATFORM_SIGNING_KEY` | Secret for receipts/status/tokens | Only if needed for signed internal output |
| `ENVIRONMENT`, `SPEC_VERSION` | Environment and `v.0.1-Alpha` | Same environment/version |

Configure a dead-letter queue and Cron recovery trigger. Use separate D1 databases, R2 buckets, queues and secrets for staging/production. Pin a tested compatibility date, Worker dependencies, Go/Wasm toolchain and AI model adapter. Preview deployments must not bind production resources.

Workers memory is bounded per isolate; avoid concurrent unbounded audio buffers and unnecessary base64 copies. Cloudflare Queue messages are limited to 128 KB, so carry job IDs only. D1 has a documented 2,000,000-byte row/string/BLOB limit and 100 bound parameters per statement; keep text bounded and audio in R2. Queue retention and consumer CPU/wall time are finite; D1 jobs are the recovery source.

Track ingestion/transcription latency, storage/database errors, signature/replay failures, queue backlog, job age/retries, D1 storage/query time, R2 usage and AI spend. Apply quotas and backpressure. These are operational measurements, not a development-task dashboard.

Deployment order: verify the Go/Wasm host boundary; create isolated staging resources; apply the D1 migration; bind private R2, queues, AI and secrets; deploy API/consumer; test real registration and recordings; then promote the reviewed version. This document does not create accounts, resources or deployments.

## 12. Acceptance criteria and validation

1. Watcher completes browser USB/Wi-Fi setup and owner/dial confirmation without an app or camera, then shows only Talk and Settings. QR-profile devices retain their separate QR acceptance checks.
2. Eight-hex identity survives retry, reboot and firmware changes; expired/replayed registration sessions, competing owners and substituted keys fail.
3. Hold/release records and uploads supported PCM/WAV with explicit recording, uploading, transcribing and result states.
4. Signed acceptance requires the exact R2 original plus committed D1 ingest/job. Conflicting utterance content and nonce replay fail.
5. Duplicate delivery, Worker restarts and expired leases cannot create a second final transcript or overwrite one with a stale result.
6. Real recordings yield visible text; silence and permanent failures produce appropriate user messages.
7. Devices and owners can read only their own signed status and history. Key rotation, tampering and replay cases are tested across Worker, Go, device and browser; mobile tests apply only to other profiles.
8. Offline spool limits, reconnect, storage/database outage, retention and restore reconciliation pass fault-injection checks.
9. The first release requires no service registration, marketplace, active service, RabbitMQ connection or task-monitoring dashboard.
10. Before release, collect hardware evidence for the Watcher's two-entry Home, Shutdown-only Settings, dial gestures and USB setup. Other ESP32/UNIHIKER profiles are tested separately; simulations are labeled.

### Local schema validation

47 checks passed using SQLite 3.54.1, covering the embedded 14-table migration and synthetic integrity, transaction and restart fixtures. The complete check list is included here so this specification does not depend on a separate validation report.

These are local SQLite checks. Deployed D1 bindings, Workers AI, Go/Wasm, USB/Web Serial, cryptography and real hardware remain implementation acceptance tests; local SQL checks do not establish their behavior. Camera/BLE tests apply only to other device profiles.

| Check | Result |
|---|---|
| Initial migration applies to empty SQLite database | Passed |
| Foreign keys enabled | Passed |
| Phase 1 has 14 tables | Passed |
| No marketplace broker or monitor tables | Passed |
| USB Web Serial bootstrap stores its registration method | Passed |
| USB session cannot be approved by a QR channel | Passed |
| Registration transport cannot change after bootstrap | Passed |
| Web Serial approval binds owner and transport | Passed |
| USB confirmation retains the permanent device identity | Passed |
| Only one live QR per request | Passed |
| Owner approval requires camera channel and timestamp | Passed |
| Webcam approval stores owner and scan channel | Passed |
| Competing owner cannot overwrite approval | Passed |
| Expired approval rejected | Passed |
| Approved public key cannot be replaced | Passed |
| Registration requires final device confirmation | Passed |
| Matching owner and device key finalize registration | Passed |
| Consumed registration cannot allocate another session | Passed |
| One permanent device per registration request | Passed |
| Device IDs require eight lowercase hex digits | Passed |
| Device identity cannot be deleted and reused | Passed |
| Mobile camera uses the same approval lifecycle | Passed |
| Registered key material immutable | Passed |
| Nonce cannot replay under another purpose | Passed |
| Accepted receipt needs original object reference | Passed |
| Repeated utterance cannot create a second ingest | Passed |
| An ingest cannot borrow another device key | Passed |
| Derived bytes cannot replace original upload | Passed |
| Failed acceptance batch restores prior state | Passed |
| Acceptance and transcription job commit together | Passed |
| Job unique per accepted ingest | Passed |
| Accepted audio fingerprint immutable | Passed |
| Accepted original reference immutable | Passed |
| R2 original location immutable | Passed |
| Committed job and lease survive connection restart | Passed |
| Stale worker cannot complete a newer lease | Passed |
| More than five inference attempts rejected | Passed |
| Final transcript ingest and job complete atomically | Passed |
| One final transcript per ingest | Passed |
| Final transcript cannot be overwritten | Passed |
| History has one accepted transcript | Passed |
| History returns the correct text | Passed |
| No-speech result cannot contain invented text | Passed |
| Purged transcript cannot be restored | Passed |
| Transaction guards do not leak | Passed |
| Foreign-key integrity | Passed |
| SQLite integrity | Passed |

## 13. Official references

Reviewed on 7 December 2026. Confirm current account limits before deployment.

- [Workers WebAssembly and Go compilation](https://developers.cloudflare.com/workers/runtime-apis/webassembly/)
- [Workers limits and execution lifetime](https://developers.cloudflare.com/workers/platform/limits/)
- [Workers Web Crypto and Ed25519](https://developers.cloudflare.com/workers/runtime-apis/web-crypto/)
- [D1 atomic batch and Sessions API](https://developers.cloudflare.com/d1/worker-api/d1-database/)
- [D1 foreign-key behavior](https://developers.cloudflare.com/d1/sql-api/foreign-keys/)
- [D1 limits](https://developers.cloudflare.com/d1/platform/limits/)
- [D1 Time Travel](https://developers.cloudflare.com/d1/reference/time-travel/)
- [R2 Workers API](https://developers.cloudflare.com/r2/api/workers/workers-api-reference/)
- [R2 S3 compatibility](https://developers.cloudflare.com/r2/api/s3/api/)
- [Queues delivery guarantees](https://developers.cloudflare.com/queues/reference/delivery-guarantees/)
- [Queues retries and acknowledgments](https://developers.cloudflare.com/queues/configuration/batching-retries/)
- [Queues limits](https://developers.cloudflare.com/queues/platform/limits/)
- [Workers AI Whisper model](https://developers.cloudflare.com/workers-ai/models/whisper-large-v3-turbo/)
- [Whisper input schema](https://developers.cloudflare.com/workers-ai/models/whisper-large-v3-turbo/schema-input.json)
- [Whisper output schema](https://developers.cloudflare.com/workers-ai/models/whisper-large-v3-turbo/schema-output.json)

## 14. Watcher firmware: USB setup and two-menu UI

This section specifies the dedicated Seeed Studio SenseCAP Watcher firmware for `v.0.1-Alpha`. It overrides QR/mobile provisioning for Watcher. Users register and configure Wi-Fi in an HTTPS desktop browser over a USB-C data cable. No SenseCraft app, companion mobile app, BLE provisioning, webcam or QR scan is required for this firmware.

After successful registration, the device opens Home with exactly two entries: `Talk` and `Settings`. Settings contains exactly one entry: `Shutdown`. Setup, status and confirmation screens are temporary states, not additional Home or Settings entries. A registered device boots to that same Home even while Wi-Fi is unavailable.

### Fork and verified source baseline

| Source | Pinned reference and purpose |
|---|---|
| Requested upstream | `Seeed-Studio/OSHW-SenseCAP-Watcher` at `3ca69aefa8441f57d38993a39df714048633d032` |
| User fork | [mikro-dev/OSHW-SenseCAP-Watcher](https://github.com/mikro-dev/OSHW-SenseCAP-Watcher) |
| Specification branch | `docs/watcher-ptt-usb-spec` |
| Specification location in fork | `Documentation/Firmware_architecture_Overview/watcher_push_to_talk_spec.md` |
| Actual ESP32 firmware source | [Seeed-Studio/SenseCAP-Watcher-Firmware](https://github.com/Seeed-Studio/SenseCAP-Watcher-Firmware/tree/8e37f7ccd3d836bb99f483e0f6e74e8252406644), pinned at `8e37f7ccd3d836bb99f483e0f6e74e8252406644` |
| SDK baseline | Source README/sdkconfig identify ESP-IDF 5.2.1; board manifest requires at least 5.2.0. Pin and test a maintained, patched ESP-IDF release before shipping firmware |
| License | Apache-2.0 at both reviewed repositories; retain notices and applicable component licenses |

The requested OSHW repository contains hardware documentation and prebuilt firmware; it points to the separate firmware repository for buildable ESP32 application source. Creating the OSHW fork alone does not produce a modified firmware binary. The implementation should add a pinned source dependency under `Firmware/Source/` and a dedicated `examples/ptt_firmware/` application in that source checkout. Record local patches against the pinned source. Do not silently track a moving `main` branch or overwrite the original factory example.

This deliverable changes the specification only. It does not flash the device, modify firmware source, enable secure-boot eFuses or claim hardware validation.

### Hardware facts that affect the design

| Verified Watcher detail | Firmware/setup requirement |
|---|---|
| ESP32-S3, 8 MB PSRAM, 32 MB ESP32 flash | ESP-IDF C/C++ application with bounded buffers; Go/Wasm in the backend is separate |
| 1.45-inch, 412 × 412 display | Two large focusable menu rows and legible recording/result text |
| Wheel rotation and push button | Rotation navigates; single click selects; double click returns; Talk-only hold records |
| Bottom USB-C carries power and data | Browser instructions explicitly show the bottom port and require a data cable |
| Rear USB-C is power only | Detect no serial connection and explain which port/cable to use |
| Data connection exposes ESP32 and Himax UARTs | Select the ESP32 application port using a protocol handshake; never assume port order |
| 2.4 GHz 802.11 b/g/n Wi-Fi | Scan/configure supported 2.4 GHz networks; explain unsupported 5 GHz-only networks |
| BSP audio defaults: 16 kHz, 16 bits, one channel | Use the same PCM format as the Cloudflare ingest contract |
| Stock firmware cannot shut down while external power is present | Keep the Shutdown entry and show an unplug instruction rather than relabel it Reboot |
| Factory `nvsfactory` partition holds device data | Preserve it during development, flashing, recovery and partition changes |

The board support package defines dial A/B on GPIO 41/42 and the dial push input on I/O-expander pin 3. It exposes `bsp_system_shutdown()` and power-status helpers. Use the BSP mapping; do not treat the dial push as a direct ESP32 GPIO. Charging status alone may not reliably identify every external-power condition, particularly with a full battery; qualify the board's actual power-detection behavior on hardware.

### Minimal firmware composition

| Retain or implement | Remove from the PTT build and user experience |
|---|---|
| Board power, I/O expander, display, LVGL focus/navigation and dial input | Original task, extension, avatar, camera, model and app-connection pages |
| Microphone/I2S PCM capture while recording, optional short status tone | Wake-word engine, always-on recognition, voice assistant dialogue, TTS and original cloud voice interaction |
| Wi-Fi station mode, DNS, trusted time, HTTPS, signatures and upload/status client | SenseCraft account binding, SenseCraft MQTT/cloud task clients, BLE app onboarding and Bluetooth radio use |
| Narrow USB serial setup protocol and owner/device confirmation UI | Factory AT command console, shell commands, arbitrary file/memory access and serial factory reset |
| Encrypted persistent identity/Wi-Fi state and bounded audio spool | Task-flow engine, alarms, Grove/sensor applications, Node-RED integrations and remote business actions |
| Boot integrity, watchdogs, safe recovery and update verification infrastructure | Camera/Himax inference initialization, image capture, model downloads and their UI assets |

Disable unused functionality at build time and omit its initialization and assets. Hiding menu buttons while leaving the old application services running is insufficient. Keep board drivers needed by the retained features, including shared I/O-expander/power support. Leave the unused camera/AI power domains off where the board permits it; verify shared power dependencies before changing them. The microphone is not an always-on listener.

The production application must not initialize `app_ble_init`, `app_sensecraft_init`, `app_taskflow_init`, `app_voice_interaction_init`, `app_sensor_init`, or the old `app_at_cmd_init`. Replace the factory recorder path because it initializes wake-word/AFE models. Reuse and adapt the lower-level audio/BSP drivers instead. Firmware update recovery may remain a maintenance capability, but no OTA, model, update or debug menu is added to Home or Settings.

### Home, Talk and Settings

```text
UNREGISTERED
  USB setup instruction screen
  "Connect bottom USB-C to your computer"
  "Open the registration website"
                   |
     Wi-Fi verified + signed registration persisted
                   v
HOME                       SETTINGS
+----------------------+   +----------------------+
| Wi-Fi        Battery |   | Settings             |
|                      |   |                      |
| > Talk               |   | > Shutdown           |
|   Settings           |   |                      |
|                      |   | Double-click: Back   |
| Turn: Move           |   +----------------------+
| Click: Select        |              |
+----------------------+              v
           |                  SHUTDOWN CONFIRMATION
           v                  Cancel / Shut down
TALK                          Double-click: Cancel
+----------------------+
| Talk                 |
| Hold dial to record  |
| Release to send      |
|                      |
| Status / transcript  |
| Double-click: Back   |
+----------------------+
```

Home focuses Talk by default. Rotation switches between its two entries and wraps. Settings focuses its only Shutdown entry. A small Wi-Fi/battery indicator is passive status, not another menu. There is no History, Connect app, Network, About, Reset, Reboot, Tasks, Avatar or Extension entry. Transcript history is available on the website; the device Talk screen displays the current or latest result only.

On Talk, show `Ready`, `Recording`, `Uploading`, `Transcribing`, `Result`, or a specific error. Rotation scrolls a long transcript; it does not select another application. A short click on idle/result Talk may re-display the hold/release hint but does not record, send or execute anything. When offline, retain Home/Settings access and show Wi-Fi setup guidance in Talk. USB Wi-Fi configuration is requested from the website, not from another device menu.

Only one capture can run at a time. Ignore new recording holds while Uploading/Transcribing; show the existing progress. A recoverable transport error retains the same audio/utterance UUID and offers a dial-selectable Retry action. A terminal transcription failure offers the hold-to-record hint for a new utterance instead of resubmitting the failed job as new work. Any retry controls live within Talk; they are not additional Home entries. Full local storage blocks capture with a clear message.

### Dial gesture arbitration

| Input | Required result |
|---|---|
| Rotate with button released | Move focus on Home/Settings or scroll transcript text |
| One short click | Select the focused entry or confirmation action after the double-click window |
| Two short clicks within 300 ms of the first release | Navigate to the previous screen; cancel a confirmation; no selection action also fires |
| Double-click on Home | Stay on Home; no shutdown, reset or hidden action |
| Hold for at least 450 ms on Talk | Start recording and show the recording indicator/short start tone |
| Release after recording hold | Stop capture, finalize original audio and enqueue/upload it once |
| Hold on Home or Settings | No recording and no factory voice-assistant action |
| Recording reaches 60 seconds | Stop and finalize one recording; require release before another gesture is accepted |

Use a proposed 25 ms debounce and one central gesture classifier. Single-click actions wait until the 300 ms double-click interval expires; the second press suppresses the pending single action while classification finishes. A recognized hold cancels pending click/double-click actions. On release after a hold, suppress all generated click events for that press. Rotation during a recording hold does not navigate away.

The microphone starts when the Talk hold threshold is crossed. Show Speak now at that point so the first spoken words are not lost; do not start hidden audio capture on Home or during double-click navigation. The stock encoder's two-second long-press configuration and factory global voice callbacks must be replaced for this profile. Preserve the hardware power-on behavior from the powered-off state; software menu gestures apply only after boot.

Double-click from Uploading/Transcribing returns to Home while accepted work and safe retries continue in the background. It does not erase the spool or cancel an accepted cloud recording. Returning to Talk shows the current status. Never allow a late single-click callback from the first half of a double-click to enter a submenu or confirm shutdown.

### USB-C browser setup sequence

1. The user opens `/register/watcher` in a supported desktop browser and signs in as the intended owner. Show the bottom USB-C data port and data-cable requirement before connecting.
2. The user clicks Connect Watcher. The page requests one serial port through `navigator.serial.requestPort()` and opens the candidate with the specified serial settings. No automatic scanning or opening of unrelated ports is allowed.
3. Exchange a non-mutating hello to identify the ESP32 PTT application, protocol version, firmware build, boot nonce and device public-key fingerprint. A Himax, ROM bootloader, stock firmware or unrelated port is rejected before any credentials are sent. Explain how to select the other Watcher port. Stock firmware must first be replaced with a tested PTT image through a separate maintenance/flashing procedure; registration is not flashing.
4. The device and website show the trusted setup origin and the same grouped setup code, derived from the complete key-exchange transcript described below. The user compares the code and clicks the dial to allow a short setup session. This binds both ends of the USB session; it is not manufacturer attestation. Existing registered devices additionally require a server-signed capability from their current owner.
5. The browser asks the Watcher to scan Wi-Fi. The device returns a bounded local list of supported SSIDs and signal/security information. The user chooses a network or enters a hidden SSID and password. Wi-Fi credentials travel only over the protected USB session to the Watcher; they are never submitted to Workers/D1/R2, analytics, URLs or browser persistent storage.
6. Stage the Wi-Fi configuration and test association, DHCP, DNS and TLS connectivity to the configured platform. Show progress and useful errors for wrong credentials, missing network and unavailable internet. Only supported personal security modes proven by the selected SDK are enabled; enterprise/captive-portal provisioning is deferred. Preserve the previously working Wi-Fi profile until the replacement passes.
7. The device creates a signed registration bootstrap with `registration_method=web_serial`, its persistent request UUID and public key. The browser can relay the exact signed request/response over its authenticated HTTPS connection, so initial registration messages do not depend on pre-existing device internet credentials. The Worker produces the same key-bound, expiring registration session used by the platform; no QR is rendered for Watcher.
8. The owner reviews and approves on the website. The Worker records `scan_channel=web_serial` for this session and returns a signed owner approval. Relay it to the device. The device verifies the platform signature, shows the intended owner and requires a dial click before signing final registration.
9. Submit the device-signed finalization. The Worker creates or recovers the permanent eight-hex ID and returns its signed receipt. The browser is a relay and cannot choose a replacement device key, alter ownership or generate the device ID.
10. The device verifies the receipt and atomically persists its identity, verified registration receipt and tested Wi-Fi profile. It acknowledges `registered=true` only after durable commit. The website confirms that acknowledgment, shows the device ID and closes the serial session. The device automatically enters Home with exactly Talk and Settings, focused on Talk.

Successful first-time setup requires both a verified registration receipt and tested Wi-Fi settings. A lost connection or power interruption resumes with the same device key/request UUID; never allocate a second identity simply because the browser missed the acknowledgment. If the platform completed registration before a cable disconnect, recover its receipt idempotently. A registered device with failed Wi-Fi returns to Home with an offline indicator, not to a fresh-registration state.

For later Wi-Fi changes, connect the same device to the website, authenticate its existing owner and request a temporary setup overlay. A physical dial click permits the session; double-click declines/returns. Do not add a Setup menu item. Reject setup requests while recording and let the user return to Home first. Wi-Fi reconfiguration preserves the device ID, keys and stored recordings and does not require registering again.

### Browser and serial protocol contract

Use a current supported desktop Chrome or Edge release on a tested operating system. Feature-detect `isSecureContext` and `navigator.serial` and show an unsupported-browser page when unavailable. Web Serial requires HTTPS (localhost only for development), a user gesture for the port chooser, OS serial access and appropriate drivers where needed. Safari/Firefox and phone browsers are not the supported setup path. Browser permission alone does not authorize changing a registered device's Wi-Fi or ownership.

Use the existing USB-to-UART path to the ESP32 application. Do not assume the bottom connector is ESP32 native USB CDC. Proposed serial settings are 115200 baud, 8 data bits, no parity, one stop bit and no hardware flow control; confirm them in the firmware implementation. USB VID/PID filters may be added only after measuring real descriptors and are a convenience, not authentication. Never assume a fixed COM number, device path or ordering of the two UARTs.

The proposed application protocol is `watcher-ptt/1`. Each frame is one UTF-8 JSON object followed by LF, with a 16 KiB maximum encoded frame. Fields include protocol version, a fresh boot/session identifier, request UUID, monotonically increasing sequence, operation and body/encrypted envelope. Reject malformed, oversized, out-of-order and wrong-session frames. Frame parsing is bounded; ignore bounded boot-log noise only before a successful hello. Once a session is established, arbitrary text is not accepted as an executable command.

```json
{
  "protocol": "watcher-ptt/1",
  "id": "<request UUID>",
  "session_id": "<setup session UUID>",
  "seq": 1,
  "op": "wifi.stage",
  "encrypted": {
    "mode": "auth",
    "suite": "HPKE-P256-HKDF-SHA256-AES128GCM",
    "enc": "<base64 encapsulated key>",
    "ciphertext": "<base64 protected configuration>"
  }
}
```

The example specifies a protected envelope, not an implementation of a new cipher. Use a reviewed RFC 9180 HPKE implementation in authenticated mode with DHKEM(P-256, HKDF-SHA256), HKDF-SHA256 and AES-128-GCM. Each endpoint generates fresh session authentication and recipient key pairs. Bind both endpoints' public keys, protocol, trusted origin, device identity public key, browser nonce, device boot nonce, session ID and expiry into one canonical JCS transcript. The device signs that transcript with its persistent Ed25519 identity key. Each receiver uses the peer authentication key from that confirmed transcript; unauthenticated HPKE base mode alone does not authenticate the sender.

Before accepting setup commands, both screens display the same grouped 24-hex-character (96-bit) prefix of SHA-256 of that complete transcript. The user compares all groups and confirms with the dial; every changed transcript requires a new comparison. The device accepts only one candidate session awaiting confirmation, rate-limits restarts and requires physical consent again after failure. After registration, the browser also obtains the full expected device identity key from the authenticated platform and verifies it before proceeding. The setup code is temporary and is separate from the permanent eight-hex device ID.

Protect both directions after confirmation, including credentials, commands, acknowledgments and progress. Use direction-specific HPKE contexts, bind the transcript digest in `info`, and bind protocol, operation, request ID and sequence in authenticated associated data. Reject unexpected sender keys, replays or sequence gaps without executing a command; start a fresh confirmed session after disconnect/reset. Do not fall back to plaintext when an embedded library lacks support. Pin the libraries and cross-platform test vectors and review the complete handshake before release: choosing HPKE alone does not establish protocol security.

This design addresses substitution on an untrusted serial link when comparison and verification are performed. It does not protect against a compromised browser, malicious installed firmware or an ignored code mismatch. Platform-signed owner approval and physical final registration confirmation remain required.

| Operation | Authorization and behavior |
|---|---|
| `hello` | Public bounded capabilities/identity fingerprint; no secret, owner details or Wi-Fi password |
| `session.open` | Confirm the full key-exchange transcript physically; registered device also checks owner-bound platform capability; maximum five-minute session |
| `wifi.scan` | Active authorized session; return at most 32 local results; no backend SSID logging |
| `wifi.stage` | Protected credential payload; validate lengths; stage without overwriting the working profile |
| `wifi.test` | Bounded asynchronous connectivity test; never echo the password |
| `registration.bootstrap` | Return/relay the exact signed request bound to device key, request UUID and `web_serial` method |
| `registration.approval` | Receive and verify the signed platform owner approval; display physical confirmation |
| `registration.finalize` | Return the device-signed confirmation; no host-selected identity |
| `registration.receipt` | Verify and durably persist the platform receipt plus tested Wi-Fi; then show Home |
| `wifi.commit` | Existing owner only, after a successful test; preserve permanent registration |
| `status` | Authorized bounded status; no private keys, passwords or raw audio |
| `session.close` | Drop temporary permission, clear ephemeral keys/credential buffers and release the port |

Commands acknowledge within a proposed two seconds and publish separate progress events for longer operations. Wi-Fi tests time out visibly after 30 seconds and are retryable. Duplicate request IDs return their original operation outcome without repeating destructive work. Wi-Fi/session secrets expire and are cleared from RAM on cancel, timeout or disconnect; committed credentials remain in protected device storage. The protocol has no shell, arbitrary URL execution, private-key export, factory erase or unrestricted flashing operation.

Keep production logs off the setup channel while it owns UART access. Disable the factory AT interpreter rather than multiplexing privileged commands with setup JSON. Do not intentionally toggle DTR/RTS or send bootloader/esptool sequences during registration. Tolerate incidental OS/driver resets by detecting the new boot identifier and restarting the handshake without discarding permanent identity. Only one browser tab may own the setup session. On completion/cancel, stop reader loops, release stream locks and close the port; offer browser-permission revocation where supported.

### Talk implementation, storage and identity

Use microphone/I2S capture directly for signed PCM16 mono 16 kHz or its WAV container. At 60 seconds the PCM payload is 1,920,000 bytes, within the platform's 2 MiB limit. Stream captured data into a bounded durable spool; avoid holding an entire retry history in PSRAM. Persist utterance UUID, device sequence, exact byte digest, format, length and upload state alongside each file. Device and backend signatures must interoperate using reviewed Ed25519/RFC 9421 implementations; confirm library support in the chosen ESP-IDF build.

The source factory partition table has two 12 MiB OTA app slots and about 6 MiB of `storage`; it cannot be assumed to hold the general five-recording spool at the maximum duration. This Watcher profile targets two 60-second recordings and reports `max_spooled_recordings=2`. Validate at least the two exact files plus filesystem, metadata, write-recovery and wear/GC reserve on the shipped partition map. Remove unused UI/model assets to meet the measured storage budget; fail capacity checks rather than silently overwrite recordings or claim five slots. A future larger spool needs a reviewed partition or storage design.

Persist the device private key, immutable ID, registration request UUID, Wi-Fi and signed receipt using encrypted NVS or an equivalent reviewed protected-storage design. Never store the private key in the browser or cloud. Use versioned records, checksums and an atomic commit marker so power failure cannot leave half a registration or half a Wi-Fi replacement. Preserve the original factory data separately. Secure boot/flash encryption provisioning needs a tested manufacturing/recovery procedure; this specification does not burn irreversible eFuses.

Boot reads and verifies the saved registration. A valid registered device immediately shows the two-item Home and reconnects Wi-Fi in the background. Missing/corrupt credentials show the USB recovery instruction with a stable identity-recovery path; firmware must not silently create a new account/device. Device key recovery is owner-authorized and retains the original ID. A server denial or suspension cannot be bypassed by local re-registration.

Normal voice traffic goes directly from the Watcher over Wi-Fi to `POST /api/ingest`; USB is for setup and maintenance, not a required recording connection. Read signed results from `/api/ingests/{ingest_id}`, display text on Talk and retain cloud history. No SenseCraft task engine, marketplace routing, external action execution or RabbitMQ dependency is introduced.

### Shutdown and power behavior

Selecting Settings → Shutdown opens a dial-operated confirmation with Cancel selected by default. Rotate to Shut down and single-click to confirm. Double-click returns to Settings without powering off. No swipe or touchscreen interaction is required, and the Settings menu remains a one-item menu.

On confirmation, stop new capture/setup operations, finish or safely checkpoint local file/identity writes, close transient network/serial sessions and preserve the upload spool. Do not wait indefinitely for cloud transcription. On battery power, use the qualified BSP shutdown path after safe persistence. Preserve the hardware's normal power-on and emergency power controls.

When external USB power prevents true shutdown, show `Unplug USB to power off`. Do not rename Shutdown to Reboot, reset the device, erase credentials or falsely show Power off while active. Pause new recording, preserve state and wait for verified external-power removal; double-click cancels back to Settings. The actual power-off sequence, full-battery USB detection and automatic power-on when reconnecting power must be verified on the target hardware. Standby/deep sleep is not reported as a true hardware power-off.

### Firmware adaptation map

Paths below refer to the pinned buildable firmware repository, not to nonexistent source files in the OSHW documentation fork.

| Existing source | Required adaptation |
|---|---|
| `examples/factory_firmware/main/main.c` | Reference for board/event setup; create a minimal PTT application that initializes only retained services |
| `components/sensecap-watcher/include/sensecap-watcher.h` and `sensecap-watcher.c` | Retain verified pins/audio/power drivers; replace global dial callbacks; avoid initializing unused AI/camera functions |
| `examples/factory_firmware/main/view/ui/screens/ui_Page_Home.c` and `ui_Page_Set.c` | Reference layout only; implement exactly Talk/Settings and Shutdown with no hidden old routes |
| `examples/factory_firmware/main/view/view.c` and `view/ui_manager/ui_events.c` | Replace task-driven navigation with the explicit setup/home/talk/settings state machine and gesture classifier |
| `examples/factory_firmware/main/app/app_audio_recorder.c` | Replace wake-word/AFE startup with deliberate hold-to-record capture |
| `examples/factory_firmware/main/app/app_wifi.c` | Adapt station scan/connect and rollback; remove mobile/SenseCraft provisioning coupling |
| `examples/factory_firmware/main/app/at_cmd.c` | Disable factory console; implement the narrow framed USB setup protocol in a separate module |
| `examples/factory_firmware/partitions.csv`, SDK/component manifests | Preserve factory data; prove spool/OTA capacity; pin dependencies and remove unused feature dependencies |

Proposed new application modules are `ptt_ui`, `ptt_input`, `ptt_serial`, `ptt_wifi`, `ptt_identity`, `ptt_audio`, `ptt_spool`, `ptt_api` and `ptt_power` under `examples/ptt_firmware/`. Firmware handlers must post events to a UI owner task and use LVGL's locking rules; serial, audio, flash and TLS work must not block dial/navigation callbacks.

Keep firmware below `devices/seeed-watcher/` in the product repository, with an explicit mapping to the pinned source application in the OSHW fork's `Firmware/Source/` dependency. Keep the browser setup page under `backend/workers/api/`; a mobile project is not required for this Watcher release. Retain upstream license notices and make the documented source revision reproducible.

### Cloudflare registration changes for USB

`POST /v1/registration-sessions` accepts a device-signed `registration_method=web_serial`. Bind it to the request UUID/key and session; it cannot be changed after creation. QR remains a separate supported method for other device profiles, not an alternate mandatory step for this Watcher firmware.

The authenticated owner's approval route records `scan_channel=web_serial` only for a session created with that method. The existing column name is retained for compatibility but now identifies the approval transport. For `registration_method=qr`, only `mobile_app` or `webcam` is allowed. The SQL in Section 7 defines these constraints. The server derives permitted approval channels from the stored method and authenticated flow, rather than trusting a client label.

Return platform-signed approval/receipt messages usable over either Wi-Fi or a transparent USB browser relay. Include method, key thumbprint, request/session IDs, owner, expiry and fresh challenge bindings. USB possession is not account ownership: registered-device setup requires the current owner's server authorization. Wi-Fi passwords/SSID scan results are outside D1 registration/history records. No fleet-management dashboard, new service tables or mobile backend is required to implement this setup page.

For later Wi-Fi changes, `POST /api/devices/{id}/setup-capabilities` requires the current owner's authenticated session and CSRF protection. Verify a device-signed setup challenge and active device/key state, then sign a capability bound to the owner, device ID/key, complete USB transcript digest, allowed Wi-Fi operations and an expiry no later than five minutes. The device verifies it against its platform trust root and current boot/session before allowing commands. Bind capabilities to fresh challenges in the existing nonce/replay mechanism, audit issuance without secrets, and reject old capabilities after reboot or a new session. A cable connection or browser-supplied owner name alone cannot authorize reconfiguration.

### Firmware and browser acceptance criteria

1. A new PTT-flashed Watcher completes Wi-Fi setup and registration through the bottom USB-C port and a desktop browser, with no phone, app, Bluetooth, QR scan or webcam.
2. Wrong UART, rear power-only port, charge-only cable, missing permission, unsupported browser, busy port and stock firmware have specific recovery messages; no credentials are sent before device verification.
3. Wi-Fi credentials stay out of cloud requests, browser persistent storage, logs and diagnostics. Wrong-password/timeouts do not replace a known-working profile.
4. Owner approval, physical device confirmation and verified durable receipt are all required. Unplug/reboot at every setup stage recovers one permanent device ID.
5. After registration and on every registered reboot, Home contains exactly Talk and Settings. Settings contains only Shutdown. No original app/task/camera menu is reachable.
6. Rotation, single-click and double-click match the navigation table. Double-click never also executes a single-click action, registers a device or confirms shutdown.
7. Hold/release records only inside Talk, with no wake-word listening; the 60-second auto-stop produces exactly one upload. The device shows the signed transcript and never executes it.
8. Two maximum-duration spool entries, full-spool rejection, low-storage/error recovery and power-loss-safe file/identity persistence are demonstrated on the chosen partition map.
9. Shutdown works on battery after checkpointing. USB-powered shutdown preserves the Shutdown label and uses the unplug prompt; it never silently reboots. Full-battery USB and unplug/replug cases are measured.
10. The build has no SenseCraft/BLE/task/AI camera initialization or original AT command surface. Network capture shows only approved platform/DNS/time/update traffic; the documented microphone and camera power states match actual hardware.
11. Firmware build/flash instructions identify the exact source/SDK revisions and preserve `nvsfactory`. Use app-only flashing only when bootloader/partition compatibility has been verified; do not copy a blanket full-chip erase command into user setup.
12. End-to-end tests cover serial replay, oversized frames, substituted sender/recipient keys, setup-code mismatch, modified owner approval/capability, interrupted Wi-Fi commit, device-key recovery and server suspension. Hardware results must name the board revision, firmware build, browser and OS.

### Watcher and browser sources

The source review supports this design; hardware, serial crypto interoperability, browser setup and firmware build/flash have not been executed by writing this specification.

- [OSHW firmware README and source repository pointer](https://github.com/Seeed-Studio/OSHW-SenseCAP-Watcher/blob/3ca69aefa8441f57d38993a39df714048633d032/Firmware/README.md)
- [Watcher hardware, display, Wi-Fi and USB ports](https://github.com/Seeed-Studio/OSHW-SenseCAP-Watcher/blob/3ca69aefa8441f57d38993a39df714048633d032/Documentation/Product_Overview/watcher_hardware_overview.md)
- [Stock shutdown and external-power behavior](https://github.com/Seeed-Studio/OSHW-SenseCAP-Watcher/blob/3ca69aefa8441f57d38993a39df714048633d032/Documentation/Product_Overview/watcher_operation_guideline.md)
- [Dual UART and factory-partition preservation](https://github.com/Seeed-Studio/OSHW-SenseCAP-Watcher/blob/3ca69aefa8441f57d38993a39df714048633d032/Documentation/Firmware_architecture_Overview/watcher_idf_installation.md)
- [Pinned BSP pins, audio and power API](https://github.com/Seeed-Studio/SenseCAP-Watcher-Firmware/blob/8e37f7ccd3d836bb99f483e0f6e74e8252406644/components/sensecap-watcher/include/sensecap-watcher.h)
- [Pinned factory initialization](https://github.com/Seeed-Studio/SenseCAP-Watcher-Firmware/blob/8e37f7ccd3d836bb99f483e0f6e74e8252406644/examples/factory_firmware/main/main.c)
- [Pinned partition layout](https://github.com/Seeed-Studio/SenseCAP-Watcher-Firmware/blob/8e37f7ccd3d836bb99f483e0f6e74e8252406644/examples/factory_firmware/partitions.csv)
- [Web Serial permissions, ports, streams and control signals](https://developer.chrome.com/docs/capabilities/serial)
- [HPKE standard, RFC 9180](https://www.rfc-editor.org/rfc/rfc9180.html)
