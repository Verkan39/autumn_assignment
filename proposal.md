# Channel i Wallet and Digi Pravesh 2.0 — Proposal

## 1. Summary, problem, and goals

Today’s Digi Pravesh QR is a static, unsigned identifier that requires an online lookup and exposes more personal information than each gate needs. This project replaces it with **Channel i Wallet**, which stores signed credentials and lets people choose claims to share, and **Digi Pravesh 2.0**, which verifies presentations offline while preserving amenity policies, resident and visitor flows, logs, and occupancy. The issuer and wallet form the first half; the verifier upgrade is the second. A configurable seeded data source supports test roles, and brownie features follow the MVP.

## 2. System and components

- **Issuer:** Django backend reads Channel i attributes, issues and renews credentials, handles revocation, and publishes signing keys and status lists.
- **Holder:** Flutter wallet authenticates through Omniport OAuth, stores credentials, and creates selective presentations with a device-key proof.
- **Verifier:** upgraded Digi Pravesh verifies presentations offline, applies amenity policy, and records entry and exit.

Both Flutter apps and the shared Dart package `credential_core` will live in one repository. The package implements credential and presentation formats and verification checks against published test vectors. The backend uses PostgreSQL, Celery, and Redis.

## 3. Planned MVP scope

### 3.1 Issuer backend and wallet

The first half will deliver:

- Channel i OAuth 2.0 sign-in through the system browser, with an issuer OAuth application requesting the data points needed for credentials.
- Student, Faculty/Staff, and Residence credential types. The claim mapping below uses the Channel i model attribute paths identified in the existing integration and project analysis. These paths must be checked against the exact OAuth consent data-point identifiers when the issuer OAuth application is configured.
- SD-JWT credentials with separately salted disclosures and issuer signatures.
- A non-exportable device key generated in Android Keystore or iOS Secure Enclave, with each credential bound to that key.
- Short-lived credentials renewed before expiry while the person's Channel i status remains valid. The issuer renewal task will issue a fresh credential for each enrolled, active device, bound to that device's public key; credentials will not be copied between devices. Each wallet will securely fetch its own renewed credential through the authenticated issuer API during background sync and catch up when the app resumes. A push, if used, will only signal that an update is available; credentials will never be sent in push payloads. Renewal stops when the person is no longer eligible or the device is revoked.
- A configurable seeded data source mirroring the relevant Channel i kernel models (Person, Role with active status, Student, FacultyMember, NonTeachingStaff, Branch, Degree, Department, Residence, and residential information), selected with `DATA_SOURCE=seeded`. It ships with a fictional demo dataset matching the live gate test (residents and visitors of Rajendra Bhawan, faculty and staff, a person with two staff roles, a graduate, and a guest), and the data can be edited in the admin to simulate changes such as a new hostel or graduation. Issuance reads people only through a data-source interface, so the Channel i OAuth source replaces it without changing issuance.
- Wallet credential cards and status, a per-presentation consent screen with a toggle per field, verifier presets, and a holder confirmation step.
- A presentation QR containing the credential, selected disclosures, and a device-key proof with current time. Its refresh interval will be configurable through app environment/build configuration (`QR_REFRESH_INTERVAL_SECONDS`), set to 30 seconds initially, and easy to change.
- Biometric or device-PIN protection before presentation, screenshot blocking on the presentation screen, and suppression of credential data in notifications and app-switcher previews.
- A local sharing history recording when, which credential, which fields, and which verifier when known.

### 3.2 Revocation and key management

The issuer will provide:

- A compressed bitstring Status List following the [IETF Token Status List](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-status-list) model. Each credential carries a status-list URI and assigned index; its `Credential` row stores the list reference and index. The database records revocations only in `CredentialRevocation`; the issuer builds each signed bitstring with `0` for unrevoked credentials and `1` for revoked credentials at their assigned indexes.
- A signed Status List Token endpoint with the required `iat`, a `ttl` of 24 hours, and HTTP caching headers; this profile omits the optional `exp` claim. `STATUS_LIST_SYNC_INTERVAL_HOURS` is initially 3, so verifiers attempt a background sync every three hours. The issuer re-signs the list at least every hour (`STATUS_LIST_RESIGN_MINUTES=60`), even when nothing has changed, so every published token carries a recent `iat`. A verifier accepts a cached list only while both limits hold: no more than 24 hours since the issuer signed it (its `iat`), and no more than 24 hours since the verifier downloaded it (`STATUS_LIST_MAX_OFFLINE_AGE_HOURS=24`). Because a downloaded list is at most about an hour old, it stays usable offline for roughly 23–24 hours. Measuring age from `iat` means an outdated list served by a stale cache or an attacker is rejected even if it was downloaded recently. Verifiers display time since the last successful sync and fail closed after the limit until a sync succeeds.
- Admins can revoke individual credentials. A user-facing device-management page will let a user revoke a lost device; the issuer marks every credential bound to that device as revoked and publishes an updated signed list. Re-enrolment on a new phone creates a new non-exportable key and issues credentials bound to that new device.
- **Revocation processing:** after an authorized admin revokes a credential, the backend inserts one `CredentialRevocation` row with its `credential_id` and `revoked_at` (the credential ID makes the operation idempotent). A Celery task rebuilds the signed Status List from each credential's `status_list_index`: it sets the bit to `1` when a revocation row exists and leaves it `0` otherwise. The issuer updates the list version, digest, and issue time, signs it with the issuer key through AWS KMS, and publishes it at the Status List URI. A scheduled Celery task also re-signs the unchanged list every hour so its `iat` stays recent. DigiPravesh verifiers fetch and validate the new list, then reject presentations whose indexed bit is `1`. Offline verifiers learn about a revocation only after syncing; they sync every three hours, accept a cached list for at most 24 hours after the issuer signed it, and fail closed after that limit.
- **Issuer key custody:** use AWS KMS for the production ES256 signing key, with an HSM-backed `ECC_NIST_P256` key using `ECDSA_SHA_256`. The issuer backend uses its AWS service identity to request signatures; environment configuration stores only the KMS key ID or ARN, never private-key material. Keep development and production keys separate, restrict IAM permissions, and audit signing, rotation, and revocation events. AWS KMS returns ECDSA signatures in DER format, so use a maintained JOSE library/adapter to encode the JWS ES256 signature format. Finalize the AWS region, service identity, availability/recovery behavior, and audit retention during development.
- Planned issuer signing-key rotation: pre-publish the next public key in JWKS while the old key continues signing, allow at least 48 hours for gatekeepers to sync, and switch only after every active registered gatekeeper device has authenticated its acknowledgement of the expected key ID and thumbprint and an authorized admin approves the cutover. If any device has not acknowledged, email the outstanding device IDs, amenities, and last-sync times to the official Channel i issuer mailbox configured by `ISSUER_ALERT_EMAIL`; keep the old key active until each device reconnects or is formally retired. Keep the old public key available until all credentials it signed expire. For a suspected compromise, immediately stop signing with the key, remove its public key from JWKS, publish a separate revoked-`kid` update, and require gatekeepers to sync and acknowledge it; disconnected devices cannot receive this emergency update until they reconnect.
- Documented protection and access arrangements for the issuer private key; it will not be stored in the database or committed to Git.

### 3.3 Digi Pravesh 2.0 verifier

The second half will upgrade the existing Digi Pravesh Flutter app and retain its current capabilities. It will deliver:

- Preserve DigiPravesh 1.0's staff sign-in and authorization sequence: the staff member authenticates with Channel i OAuth through the system browser; the backend exchanges the OAuth code, retrieves the authenticated Channel i identity, maps its stable subject to DigiPravesh `Person`, and checks for an active Admin or Gatekeeper assignment for the requested amenity. On success, the backend issues a DigiPravesh app-session token to the Flutter app, which sends it in the `Authorization` header on later API requests. The app-session token is distinct from the Channel i OAuth token. Each DigiPravesh session expires exactly 12 hours after creation and can be revoked sooner; no inactivity timeout is used. The server stores only its token hash in `StaffSession` and checks the session and active amenity membership when authorizing requests. A fresh sign-in creates a new session token.
- For the MVP, designated central operators manage Admin and Gatekeeper assignments through Django admin. They search by the institution's employee ID, resolve it through an approved Omniport/Channel i directory lookup to the stable OAuth subject, create the DigiPravesh `Person` record if it does not exist (the database generates its internal ID), then create or deactivate the `AmenityMembership` for the selected amenity and role. The first OAuth sign-in matches the returned subject to that pre-provisioned `Person`; no membership means access is denied, and OAuth never grants a role by itself. Staff cannot grant themselves roles. `AmenityMembership` writes must be available only through the authenticated Django admin workflow: verifier/mobile APIs are read-only for membership authorization and cannot create, edit, or deactivate memberships; direct production database writes are restricted to controlled operations. Bootstrap the first operator through a controlled deployment procedure; define grant/revocation audit fields during implementation. The employee-ID-to-OAuth-subject mapping and directory lookup still need confirmation.
- Fast continuous QR scanning and verification of issuer signature, disclosure hashes, holder key-binding proof, proof freshness (allowing for small clock differences), credential expiry, and revocation status.
- Amenity policies that decide which claims to request and which resident or visitor flow to start.
- Resident entry and exit, plus visitor entry with purpose and host and exit recorded against the same visit.
- Photo checking using a cached or online-fetched photo whose hash matches the credential's photo hash.
- Clear green or red results that show only revealed claims and give a specific failure reason.
- Offline verification and logging using cached public keys, Status List, and amenity policy, with the age of revocation data shown.
- Durable offline log queuing and synchronization that does not lose or double-count entries or exits after app termination or concurrent offline use.
- Attribute each visit and scan event to both the registered verifier device and the authenticated DigiPravesh staff session; derive the responsible person and amenity role through the session's membership.
- Existing admin logs, filters, occupancy, and CSV export, with the QR type recorded for each entry.

## 4. Existing Digi Pravesh reuse and requested OAuth fields

The verifier will build on the existing Digi Pravesh Flutter app and Omniport backend. It will retain the API shape (`user`, `entry`, `exit`, `logs`, `occupancy`, `auth/gatekeeper`, `auth/admin`) where possible, document endpoint changes, and preserve amenity, resident/visitor, logging, and occupancy flows. Staff authentication remains Channel i OAuth, and DigiPravesh role authorization remains a separate backend check: OAuth identifies the person, then an amenity-scoped Admin or Gatekeeper assignment grants access. The backend issues a separate DigiPravesh app-session token for subsequent requests. Credential verification uses signed wallet presentations. The implementation will document what is kept, changed, or added.

The wallet will request the minimum person data needed for credential claims. Omniport maintainers review the app request, and each user consents separately. The OAuth guide provides some exact response paths; paths inferred from existing model attributes and the guide's nested camelCase example are marked **Derived** and must be validated during development.

| Requested field | Candidate OAuth response path | Reason | Basis |
|---|---|---|---|
| Student role and status | `person.roles[].role`, `person.roles[].activeStatus` | Establish current Student eligibility. | Documented |
| Enrolment number | `student.enrolmentNumber` | Identify the student record and support entry logs. | Documented |
| Degree | `student.branch.degree.name` | State the degree name, such as `B.Tech`, `M.Tech`, `BS-MS`, or `Int. M.Tech`. | Derived; assumed to be the degree name until confirmed against an approved OAuth response |
| Branch | `student.branch.name` | Support amenity policies that use branch. | Derived |
| Current year | `student.currentYear` | Support checks that use study year. | Derived |
| Student department | `student.department.name` | Provide the Student department claim required by the assignment. | Derived; validate |
| Faculty/Staff role and status | `person.roles[].role`, `person.roles[].activeStatus` | Establish current Faculty/Staff eligibility. | Documented |
| Faculty/Staff department | `facultyMember.department.name` | State the department in the staff credential. | Derived |
| Faculty/Staff designation | `facultyMember.designation` | Provide the designation claim required by the assignment. | Derived; validate |
| Residence / hostel | `residentialInformation.residence.name` | Determine whether the holder resides at the amenity. | Derived |
| Residence room number | `residentialInformation.roomNumber` | Provide the room number required by the assignment. | Derived; validate |
| Full name | `person.fullName` | Preserve named logs and display where policy requires it. | Documented |
| Display picture | `person.displayPicture.url` | Retrieve the image used for the credential photo hash. | Derived; validate access |
| Credential validity | Issuer-set `iat` / `exp` | Set credential lifetime and renewal checks. | Issuer-generated; not OAuth data |

<!-- Some response paths are derived from the OAuth example's naming style and must be checked against an actual approved OAuth response during development. -->

For photo verification, the issuer hashes the original image bytes; the verifier caches and hashes those same bytes before resizing for display. Keep an old photo version available while unexpired credentials still refer to its hash. Multi-role handling is decided: a Student credential needs an active Student role and a student record; each active FacultyMember or NonTeachingStaff role with its record gives its own Faculty/Staff credential, so a person holding both roles receives two; a Residence credential needs a residence record and at least one Student or Faculty/Staff credential, so it stops when the person graduates or leaves; other roles, such as Guest, receive none. The complete role catalog still has to be confirmed against Omniport.

Sources:

- [Digi Pravesh backend `utils/user_details.py` (`dev`)](https://github.com/Verkan39/omniport-app-digi-pravesh/blob/dev/utils/user_details.py) and [`views/user.py` (`dev`)](https://github.com/Verkan39/omniport-app-digi-pravesh/blob/dev/views/user.py): existing person-field access and photo URL.
- [Omniport OAuth2 guide](https://github.com/IMGIITRoorkee/omniport-docs/blob/master/docs/source/how_to/use_oauth2.rst): app scopes, user consent, and example response paths.
- [App role configuration](https://github.com/IMGIITRoorkee/omniport-docs/blob/master/docs/source/references/config_files/app/config_yml.rst) and [role status reference](https://github.com/IMGIITRoorkee/omniport-docs/blob/master/docs/source/references/formula_one/functions/if_role.rst): role and status examples.
- `obs.md`: analysis of the existing integration and Channel i model fields.

## 5. Data, API, and implementation constraints

- **Mobile:** Flutter, Material 3, and *Riverpod for app state and dependency wiring. `flutter_secure_storage` will hold credential data, `local_auth` will support biometrics, and a maintained QR scanner such as `mobile_scanner` will handle scanning. Platform channels or a maintained plugin will access non-exportable platform keys. Riverpod is selected for its lower ceremony around asynchronous app state and testable dependency overrides; `credential_core` remains independent of the state-management framework.
- **Backend:** Django and Django REST framework for issuance, renewal, revocation, Status List and JWKS endpoints, Django admin role assignment for amenity-scoped Admin/Gatekeeper memberships, and device-management web page.
- **Database:** PostgreSQL 15 or later. The backend will store as little personal data as possible and will not retain a copy of every credential's claims longer than necessary.
- **Background work:** Celery with Redis for Status List regeneration/signing, credential renewal, and processing synced entry logs.
- **Cryptography:** use established libraries, not custom primitives. Credentials use **SD-JWT** selective disclosure with SHA-256 and a fresh random salt of at least 128 bits per claim. **ES256** signs issuer credentials and holder key-binding proofs; the non-exportable P-256 holder key is generated in Android Keystore or Apple Secure Enclave. Android Keystore may provide hardware-backed or software-backed protection depending on the device; the app will inspect and document the security level, while accepting a Keystore-managed non-exportable key for the MVP ([Android](https://developer.android.com/privacy-and-security/keystore), [Apple](https://developer.apple.com/documentation/security/protecting-keys-with-the-secure-enclave)). Issuer keys are published through JWKS and rotated; revocation uses a signed, compressed Token Status List. A SHA-256 hash of the original profile-image bytes supports offline photo matching.
- **QR capacity and scan speed:** presentations must fit in a QR code that a normal phone camera can scan in under one second. Measure and document presentation payload sizes, and keep them within this target. The current test vectors measure 1,308–1,920 bytes before QR encoding (see [credential-and-presentation-format.md](credential-and-presentation-format.md#4-test-vectors)); scan speed on real phones still has to be checked.
- **Interoperability and review:** publish a sample credential, disclosures, and presentation as test vectors. `credential_core` verification tests will use these vectors.

## 6. System constraints

- **Replay window:** the time-based MVP has no nonce and no replay records. A verifier accepts a proof up to 30 seconds old (with up to 30 seconds of future clock skew), so a captured QR can be presented again, at any gatekeeper, within that window. A QR scanned later, such as a photo shown two minutes afterwards, is rejected as stale. The challenge-response brownie feature removes this window.
- **Emergency key revocation while offline:** removing a compromised issuer key from JWKS and publishing a revoked-`kid` update only affects gatekeepers after they sync. An offline device may continue trusting its cached compromised public key and validating credentials signed by it. The issuer API records which registered gatekeeper devices have acknowledged the emergency update and identifies devices that have not synced. The issuer admin must ensure any unacknowledged device is taken out of gate service until it syncs or is formally retired; the API cannot remotely disable a disconnected device. The current design relies on this admin response and does not set an automatic maximum-age cutoff for cached issuer-key trust.
- **Offline revocation freshness:** while offline, a verifier can only check its cached signed Status List and cannot learn about revocations made after its last sync. It shows time since the last successful sync. The app attempts sync every three hours (`STATUS_LIST_SYNC_INTERVAL_HOURS=3`) and allows the cached list for up to 24 hours after the issuer signed it (its `iat`) and up to 24 hours after download (`STATUS_LIST_MAX_OFFLINE_AGE_HOURS=24`, also expressed through the token's `ttl`); after that it fails closed until sync succeeds. Because the issuer re-signs hourly, this gives roughly 23–24 hours of offline use. This profile omits the optional `exp` claim. The issuer must keep re-signing: if it stops for more than 24 hours, every verifier fails closed.
- **Presentation linkability:** presentations of the same credential, and of credentials on the same phone, can be linked by verifiers that compare records, because the credential `jti`, Status List index, and device key are always visible. Digi Pravesh logs do not store these identifiers; the remaining limits are in the threat model. Unlinkable presentations through batch issuance are possible future work.
- **Photo-byte consistency:** the issuer and verifier must hash exactly the same original image bytes. A changed image or a resized/re-encoded copy produces a different hash even if it looks identical, so the verifier must cache the matching original bytes and keep prior photo versions while unexpired credentials refer to them.

## 7. Decisions to make during development

- Validate the derived OAuth response paths against an actual approved OAuth response; the docs and existing model paths do not establish every requested field path.
- Confirm which Channel i OAuth identifier is the stable `channel_i_subject` and how Django admin will securely resolve an institution employee ID to that subject before the staff member's first DigiPravesh sign-in.
- Confirm the complete Omniport role catalog and the exact role active-status values. Multi-role handling is decided (see section 4).
- Confirm that the `degree` claim can be filled with the degree name from the OAuth response; it is assumed to be the name (for example `B.Tech`) for now.
- Configure a stable, application-level Digi Pravesh verifier identifier as `VERIFIER_AUDIENCE`, shared by wallet and verifier builds and across amenities. Its exact string will be selected when the official deployment domain or identifier is known. Amenity policies separately determine the claims needed and whether entry is allowed. The format draft omits a separate `vct` identifier; the verifier uses the role claim and the claims required by its amenity policy to interpret the presentation. Residence policy must check for residence claims because a resident may also have the Student role.


