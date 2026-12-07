# Watcher firmware update specification

Version v.0.1-Alpha · Standalone update specification · 7 December 2026

This specification covers the Seeed Studio SenseCAP Watcher firmware update and its browser-based USB setup flow. The Cloudflare backend and database specifications remain separate documents. Only the device-facing API requirements are included here.

## 1. Scope

This document specifies the dedicated Seeed Studio SenseCAP Watcher firmware update for `v.0.1-Alpha`. Watcher uses USB provisioning. Users register and configure Wi-Fi in an HTTPS desktop browser over a USB-C data cable. No SenseCraft app, companion mobile app, BLE provisioning, webcam or QR scan is required for this firmware.

After successful registration, the device opens Home with exactly two entries: `Talk` and `Settings`. Settings contains exactly one entry: `Shutdown`. Setup, status and confirmation screens are temporary states, not additional Home or Settings entries. A registered device boots to that same Home even while Wi-Fi is unavailable.

## 2. Fork and verified source baseline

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

## 3. Hardware facts that affect the design

| Verified Watcher detail | Firmware/setup requirement |
|---|---|
| ESP32-S3, 8 MB PSRAM, 32 MB ESP32 flash | ESP-IDF C/C++ application with bounded buffers; Go/Wasm in the backend is separate |
| 1.45-inch, 412 × 412 display | Two large focusable menu rows and legible recording/result text |
| Wheel rotation and push button | Rotation navigates; single click selects; double click returns; Talk-only hold records |
| Bottom USB-C carries power and data | Browser instructions explicitly show the bottom port and require a data cable |
| Rear USB-C is power only | Detect no serial connection and explain which port/cable to use |
| Data connection exposes ESP32 and Himax UARTs | Select the ESP32 application port using a protocol handshake; never assume port order |
| 2.4 GHz 802.11 b/g/n Wi-Fi | Scan/configure supported 2.4 GHz networks; explain unsupported 5 GHz-only networks |
| BSP audio defaults: 16 kHz, 16 bits, one channel | Capture 16-bit mono PCM at 16 kHz for the ingest API |
| Stock firmware cannot shut down while external power is present | Keep the Shutdown entry and show an unplug instruction rather than relabel it Reboot |
| Factory `nvsfactory` partition holds device data | Preserve it during development, flashing, recovery and partition changes |

The board support package defines dial A/B on GPIO 41/42 and the dial push input on I/O-expander pin 3. It exposes `bsp_system_shutdown()` and power-status helpers. Use the BSP mapping; do not treat the dial push as a direct ESP32 GPIO. Charging status alone may not reliably identify every external-power condition, particularly with a full battery; qualify the board's actual power-detection behavior on hardware.

## 4. Minimal firmware composition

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

## 5. Home, Talk and Settings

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

## 6. Dial gesture arbitration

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

## 7. USB-C browser setup sequence

1. The user opens `/register/watcher` in a supported desktop browser and signs in as the intended owner. Show the bottom USB-C data port and data-cable requirement before connecting.
2. The user clicks Connect Watcher. The page requests one serial port through `navigator.serial.requestPort()` and opens the candidate with the specified serial settings. No automatic scanning or opening of unrelated ports is allowed.
3. Exchange a non-mutating hello to identify the ESP32 PTT application, protocol version, firmware build, boot nonce and device public-key fingerprint. A Himax, ROM bootloader, stock firmware or unrelated port is rejected before any credentials are sent. Explain how to select the other Watcher port. Stock firmware must first be replaced with a tested PTT image through a separate maintenance/flashing procedure; registration is not flashing.
4. The device and website show the trusted setup origin and the same grouped setup code, derived from the complete key-exchange transcript described below. The user compares the code and clicks the dial to allow a short setup session. This binds both ends of the USB session; it is not manufacturer attestation. Existing registered devices additionally require a server-signed capability from their current owner.
5. The browser asks the Watcher to scan Wi-Fi. The device returns a bounded local list of supported SSIDs and signal/security information. The user chooses a network or enters a hidden SSID and password. Wi-Fi credentials travel only over the protected USB session to the Watcher; they are never submitted to the backend, analytics, URLs or browser persistent storage.
6. Stage the Wi-Fi configuration and test association, DHCP, DNS and TLS connectivity to the configured platform. Show progress and useful errors for wrong credentials, missing network and unavailable internet. Only supported personal security modes proven by the selected SDK are enabled; enterprise/captive-portal provisioning is deferred. Preserve the previously working Wi-Fi profile until the replacement passes.
7. The device creates a signed registration bootstrap with `registration_method=web_serial`, its persistent request UUID and public key. The browser can relay the exact signed request/response over its authenticated HTTPS connection, so initial registration messages do not depend on pre-existing device internet credentials. The registration API returns a key-bound, expiring session; no QR is rendered for Watcher.
8. The owner reviews and approves on the website. The registration API records the USB approval transport for this session and returns a signed owner approval. Relay it to the device. The device verifies the platform signature, shows the intended owner and requires a dial click before signing final registration.
9. Submit the device-signed finalization. The registration API creates or recovers the permanent eight-hex ID and returns its signed receipt. The browser is a relay and cannot choose a replacement device key, alter ownership or generate the device ID.
10. The device verifies the receipt and atomically persists its identity, verified registration receipt and tested Wi-Fi profile. It acknowledges `registered=true` only after durable commit. The website confirms that acknowledgment, shows the device ID and closes the serial session. The device automatically enters Home with exactly Talk and Settings, focused on Talk.

Successful first-time setup requires both a verified registration receipt and tested Wi-Fi settings. A lost connection or power interruption resumes with the same device key/request UUID; never allocate a second identity simply because the browser missed the acknowledgment. If the platform completed registration before a cable disconnect, recover its receipt idempotently. A registered device with failed Wi-Fi returns to Home with an offline indicator, not to a fresh-registration state.

For later Wi-Fi changes, connect the same device to the website, authenticate its existing owner and request a temporary setup overlay. A physical dial click permits the session; double-click declines/returns. Do not add a Setup menu item. Reject setup requests while recording and let the user return to Home first. Wi-Fi reconfiguration preserves the device ID, keys and stored recordings and does not require registering again.

## 8. Browser and serial protocol contract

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

## 9. Talk implementation, storage and identity

Use microphone/I2S capture directly for signed PCM16 mono 16 kHz or its WAV container. At 60 seconds the PCM payload is 1,920,000 bytes, within the platform's 2 MiB limit. Stream captured data into a bounded durable spool; avoid holding an entire retry history in PSRAM. Persist utterance UUID, device sequence, exact byte digest, format, length and upload state alongside each file. Device and backend signatures must interoperate using reviewed Ed25519/RFC 9421 implementations; confirm library support in the chosen ESP-IDF build.

The source factory partition table has two 12 MiB OTA app slots and about 6 MiB of `storage`; it cannot be assumed to hold five maximum-duration recordings. This Watcher profile targets two 60-second recordings and reports `max_spooled_recordings=2`. Validate at least the two exact files plus filesystem, metadata, write-recovery and wear/GC reserve on the shipped partition map. Remove unused UI/model assets to meet the measured storage budget; fail capacity checks rather than silently overwrite recordings or claim five slots. A future larger spool needs a reviewed partition or storage design.

Persist the device private key, immutable ID, registration request UUID, Wi-Fi and signed receipt using encrypted NVS or an equivalent reviewed protected-storage design. Never store the private key in the browser or cloud. Use versioned records, checksums and an atomic commit marker so power failure cannot leave half a registration or half a Wi-Fi replacement. Preserve the original factory data separately. Secure boot/flash encryption provisioning needs a tested manufacturing/recovery procedure; this specification does not burn irreversible eFuses.

Boot reads and verifies the saved registration. A valid registered device immediately shows the two-item Home and reconnects Wi-Fi in the background. Missing/corrupt credentials show the USB recovery instruction with a stable identity-recovery path; firmware must not silently create a new account/device. Device key recovery is owner-authorized and retains the original ID. A server denial or suspension cannot be bypassed by local re-registration.

Normal voice traffic goes directly from the Watcher over Wi-Fi to `POST /api/ingest`; USB is for setup and maintenance, not a required recording connection. Read signed results from `/api/ingests/{ingest_id}`, display text on Talk and retain cloud history. No SenseCraft task engine, marketplace routing, external action execution or RabbitMQ dependency is introduced.

## 10. Shutdown and power behavior

Selecting Settings → Shutdown opens a dial-operated confirmation with Cancel selected by default. Rotate to Shut down and single-click to confirm. Double-click returns to Settings without powering off. No swipe or touchscreen interaction is required, and the Settings menu remains a one-item menu.

On confirmation, stop new capture/setup operations, finish or safely checkpoint local file/identity writes, close transient network/serial sessions and preserve the upload spool. Do not wait indefinitely for cloud transcription. On battery power, use the qualified BSP shutdown path after safe persistence. Preserve the hardware's normal power-on and emergency power controls.

When external USB power prevents true shutdown, show `Unplug USB to power off`. Do not rename Shutdown to Reboot, reset the device, erase credentials or falsely show Power off while active. Pause new recording, preserve state and wait for verified external-power removal; double-click cancels back to Settings. The actual power-off sequence, full-battery USB detection and automatic power-on when reconnecting power must be verified on the target hardware. Standby/deep sleep is not reported as a true hardware power-off.

## 11. Firmware adaptation map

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

## 12. Backend integration contract

The backend and its database schema are maintained in a separate specification. This section defines only the interfaces required by the Watcher firmware and USB setup page. USB registration and setup capabilities are proposed integration requirements; the previous QR-only backend schema does not implement them. A separate backend change must support them before an end-to-end Watcher release. This document contains no database migration, backend deployment plan or backend validation report.

| Route | Watcher-facing contract |
|---|---|
| `GET /register/watcher` | Authenticated desktop setup page using Web Serial |
| `POST /v1/registration-sessions` | Relay the exact device-signed bootstrap with request UUID, public key and `registration_method=web_serial`; return a platform-signed, key-bound session with a five-minute expiry |
| `POST /v1/registration-sessions/{id}/approve` | Authenticated owner approval bound to that session and USB transport; return signed owner details for device confirmation |
| `GET /v1/registration-sessions/{id}` | Return signed status to the bound device or authorized owner for interrupted setup recovery |
| `POST /v1/devices/register` | Verify the device's physical confirmation and return the permanent device/key identity in a signed receipt; retries recover the same identity |
| `POST /api/devices/{id}/setup-capabilities` | Current owner obtains a short-lived, session-bound capability for later USB Wi-Fi changes |
| `POST /api/auth/challenges` and `POST /api/auth/token` | Prove registered-key possession and obtain a short-lived key-bound device token |
| `POST /api/ingest` | Upload one authenticated, device-signed original recording; return signed acceptance and ingest ID only after durable storage |
| `GET /api/ingests/{ingest_id}` | Return signed upload/transcription status and final text to the device or owner |
| `GET /.well-known/ptt-signing-keys` | Obtain a rotation manifest verified against the device's provisioned platform trust root |

Registration binds the immutable method, request UUID, device public key, approved owner and expiry. If the existing backend retains the column name `scan_channel`, its USB value must be `web_serial` and must match the stored registration method. Derive the allowed transport from verified server state, not a browser-supplied label. Record only one permanent identity per original request. Generate the eight-character lowercase hexadecimal ID from four cryptographically random bytes, retry uniqueness collisions, and never treat the ID as a secret credential.

The device persists its Ed25519 private key and enrollment request UUID before bootstrap. Provision the trusted platform origin and signing root independently of the browser session. Signed approval and receipt messages include method, key thumbprint, request/session IDs, approved owner, expiry and fresh challenge bindings. Expired sessions cannot finalize. Retry a lost finalization response with the same key/request; recovery after its allowed window requires authenticated owner authorization and must retain the original ID. Wi-Fi credentials and scan results never enter backend records.

For later Wi-Fi changes, the setup-capability route requires the current owner's authenticated session and CSRF protection. Verify a device-signed setup challenge and active device/key state, then sign a capability bound to the owner, device ID/key, complete USB transcript digest, allowed Wi-Fi operations and an expiry no later than five minutes. The device verifies it against its platform trust root and current boot/session before allowing commands. Record issuance without secrets and reject replay, old boots and previous sessions. A cable connection or browser-supplied owner name alone cannot authorize reconfiguration.

| Audio/API property | Required firmware behavior |
|---|---|
| Capture | Signed 16-bit little-endian PCM, mono, 16,000 Hz; raw PCM or uncompressed RIFF/WAVE |
| Bounds | 100 milliseconds through 60 seconds; maximum complete upload body 2 MiB |
| Identity and retry | Send verified device credentials, `X-Device-ID`, a fresh request ID and nonce, and the same persistent utterance UUID in `Idempotency-Key` for retries of the same bytes |
| Integrity | Send `Content-Type`, SHA-256 `Content-Digest`, `Signature-Input` and `Signature`; cover the public URI, required headers and exact bytes with RFC 9421 and the registered device key |
| Raw PCM metadata | Include signed `X-Audio-Format: pcm_s16le`, `X-Sample-Rate: 16000` and `X-Channels: 1` |
| Acceptance | Verify the platform signature and bindings to this request, device, utterance, audio digest and ingest ID before discarding local audio |
| Status | Poll signed results with a fresh request challenge, initially every two seconds, backing off to ten seconds; honor `Retry-After` and resume after reconnect |
| Terminal response | Display `completed` text, `no_speech`, `failed` or `expired` as appropriate; never execute the transcript |
| Transport failure | Keep exact audio and utterance UUID, retry with fresh authorization/nonces; a changed payload under the same UUID is a conflict |

A durable acceptance receipt permits releasing local audio, but persist the ingest ID and result-polling checkpoint until the final result is saved or acknowledged. Verify TLS certificates, platform response signatures and fresh request bindings; do not accept unsigned browser replacements for device-facing messages. A server suspension or revoked key stops requests and shows a useful error. Ownership/key recovery remains an explicit authorized backend operation and must not silently register a new identity.

## 13. Firmware and browser acceptance criteria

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

## 14. Watcher and browser sources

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
