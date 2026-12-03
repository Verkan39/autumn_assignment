# Channel i Wallet and Digi Pravesh 2.0 — Proposal (v1)

## 1. Summary

This project will build **Channel i Wallet**, a Flutter app that stores signed digital credentials on a user's phone, and **Digi Pravesh 2.0**, an upgrade of the existing gatekeeper app that verifies those credentials. The issuer backend will obtain person attributes from Channel i and issue credentials. The wallet will let a holder choose which claims to share. Digi Pravesh 2.0 will verify presentations offline, apply amenity policies, and retain the current entry, exit, visitor, and occupancy workflows.

The project is split into two halves. The first half delivers the issuer, revocation and key-management services, a shared credential implementation, and the wallet. The second half upgrades Digi Pravesh with offline verification and entry management. The work will follow the assignment's MVP requirements; brownie features are considered only after the MVP is functional.

## 2. Problem and goals

The existing Digi Pravesh QR contains an identifier, is not signed, does not change, and requires a reachable server to look up a person. It exposes a broad set of personal details regardless of the gate's needs. The proposed system replaces this identification flow with signed credentials and selective presentations.

The project goals are to:

- Issue credentials using attributes sourced from Channel i, with a configurable seeded data source for roles that are not available for testing.
- Store credentials in the wallet and support selective disclosure, holder binding, expiry, and renewal.
- Let the holder review requested fields before every presentation.
- Verify presentations on a gatekeeper device without a network, using cached issuer keys, revocation data, and amenity policy.
- Preserve Digi Pravesh's existing amenity, resident and visitor entry, logs, and occupancy capabilities.
- Minimize retained personal data and document the endpoints added or changed.

## 3. System and components

The system has three roles:

- **Issuer:** the backend reads attributes from Channel i and signs credentials with the institute issuer key. It also handles issuance, renewal, revocation, status lists, public keys, and administration.
- **Holder:** Channel i Wallet authenticates through Omniport OAuth, stores credentials, obtains the holder key, and creates presentations containing only selected disclosures and a fresh key-binding proof.
- **Verifier:** Digi Pravesh 2.0 checks presentations, applies the amenity's policy, presents the result to the gatekeeper, and records entry or exit.

The two Flutter apps and a shared Dart package named `credential_core` will live in one repository. The package will implement credential and presentation formats and verification checks, and will have unit tests run against published test vectors. The backend will use Django and Django REST framework, with PostgreSQL, Celery, and Redis as specified in the given assignment.

## 4. Planned MVP scope

### 4.1 Issuer backend and wallet

The first half will deliver:

- Channel i OAuth 2.0 sign-in through the system browser, with an issuer OAuth application requesting the data points needed for credentials.
- Student, Faculty/Staff, and Residence credential types. The claim mapping below uses the Channel i model attribute paths identified in the existing integration and project analysis. These paths must be checked against the exact OAuth consent data-point identifiers when the issuer OAuth application is configured.
- SD-JWT credentials with separately salted disclosures and issuer signatures.
- A non-exportable device key generated in Android Keystore or iOS Secure Enclave, with each credential bound to that key.
- Short-lived credentials, automatic background renewal while the person's Channel i status remains valid, and cessation of renewal when the person is no longer eligible.
- A configurable seeded data source mirroring the relevant Channel i kernel models.
- Wallet credential cards and status, a per-presentation consent screen with a toggle per field, verifier presets, and a holder confirmation step.
- A presentation QR containing the credential, selected disclosures, and a device-key proof with current time; the QR will rotate every 30 seconds.
- QR payload size measurement and reporting, targeting a payload that a normal phone camera reads in under a second.
- Biometric or device-PIN protection before presentation, screenshot blocking on the presentation screen, and suppression of credential data in notifications and app-switcher previews.
- A local sharing history recording when, which credential, which fields, and which verifier when known.

### 4.2 Revocation and key management

The issuer will provide:

- A compressed bitstring Status List in the style of the IETF Token Status List, with a status index on each credential.
- A signed Status List endpoint with caching headers, fetched by verifiers in the background.
- Admin revocation and a user-facing web flow to revoke a device, followed by re-enrolment on a new phone.
- Issuer signing-key rotation, with old credentials remaining valid until expiry and verifiers discovering new keys automatically.
- Documented protection and access arrangements for the issuer private key; it will not be stored in the database or committed to Git.

### 4.3 Digi Pravesh 2.0 verifier

The second half will upgrade the existing Digi Pravesh Flutter app and retain its current capabilities. It will deliver:

- Gatekeeper and Admin sign-in through Channel i OAuth using the system browser. Server-side session tokens will be stored hashed, expire, and be revocable.
- Fast continuous QR scanning and verification of issuer signature, disclosure hashes, holder key-binding proof, proof freshness (allowing for small clock differences), credential expiry, and revocation status.
- Amenity policies that decide which claims to request and which resident or visitor flow to start.
- Resident entry and exit, plus visitor entry with purpose and host and exit recorded against the same visit.
- Photo checking using a cached or online-fetched photo whose hash matches the credential's photo hash.
- Clear green or red results that show only revealed claims and give a specific failure reason.
- Offline verification and logging using cached public keys, Status List, and amenity policy, with the age of revocation data shown.
- Durable offline log queuing and synchronization that does not lose or double-count entries or exits after app termination or concurrent offline use.
- Existing admin logs, filters, occupancy, and CSV export, with the QR type recorded for each entry.
- Online-only acceptance of legacy `student:<id>` QR codes during migration, clearly marked unverified and switchable off per amenity.

## 5. Existing Digi Pravesh reuse

The project will be based on the existing Digi Pravesh Flutter app and its Omniport backend, rather than starting the verifier from scratch. The existing API shape (`user`, `entry`, `exit`, `logs`, `occupancy`, `auth/gatekeeper`, and `auth/admin`) will be retained where possible, with additional or changed endpoints documented. The upgrade will replace the identifier-only QR lookup as the primary identification method while preserving amenity membership, resident and visitor handling, logging, and occupancy behavior. Legacy QR acceptance will be available during migration as specified above.

The implementation plan will document which existing screens, flows, API behavior, and data structures are kept, changed, or added after the repositories are fully mapped.

### 5.1 Initial Channel i claim mapping

The existing backend's user-detail helpers and the project analysis identify these model attribute paths. They are included here as the initial source mapping; a model attribute path is not assumed to be the literal OAuth scope identifier until confirmed against Channel i's OAuth data-point catalog.

| Credential / claim | Channel i model attribute path or source | Status |
|---|---|---|
| Student: branch | `person.student.branch.name` | Identified in the existing Digi Pravesh integration. |
| Student: current year | `person.student.current_year` | Identified in the existing integration. |
| Student: degree / graduation type | `person.student.branch.degree.graduation[0]` | Identified in project analysis; used by the existing integration to distinguish UG and PG. |
| Student: department | Not established in the inspected integration. | The exact student department path remains to be verified during development. |
| Student: enrolment number | OAuth user-data response path: `student.enrolmentNumber` | Shown in the Omniport OAuth2 documentation's sample response. Confirm that this data point is enabled for the wallet application. |
| Student: role | OAuth user-data response includes `person.roles[].role` and `person.roles[].activeStatus`; the existing backend derives user type from `person.student`, `person.facultymember`, or `person.jointfaculty`. | Use active roles to determine eligibility; finalize role-to-credential handling during development. |
| Faculty/Staff: department | `person.facultymember.department.name` | Identified in the existing integration; joint-faculty handling is noted as incomplete there. |
| Faculty/Staff: designation | Not identified in the inspected integration. | Confirm the Channel i attribute and OAuth data point before specifying this claim. |
| Faculty/Staff: role | OAuth user-data response includes `person.roles[].role` and `person.roles[].activeStatus`; the existing backend recognizes faculty-member and joint-faculty models as staff. | Use active roles to determine eligibility; finalize role-to-credential handling during development. |
| Residence: hostel name | `person.residentialinformation.residence.name` | Identified in the existing integration. |
| Residence: room number | Not identified in the inspected integration. | Confirm the Channel i attribute and OAuth data point before specifying this claim. |
| Shared: full name | Existing model path: `person.full_name`; OAuth response path: `person.fullName` | Used by existing Digi Pravesh and shown in the OAuth documentation's sample response; include only where an amenity policy requires it. |
| Shared: photo source | `person.display_picture.url` | The assignment requires a photo hash in the credential; the issuer should hash the image bytes/source content, not treat the URL itself as the photo hash. |
| Credential validity | Issuer-set `iat` / `exp` values | Issuance metadata, not a Channel i person attribute. |

Sources inspected: [Digi Pravesh backend `utils/user_details.py` on `dev`](https://github.com/Verkan39/omniport-app-digi-pravesh/blob/dev/utils/user_details.py), [backend `views/user.py` on `dev`](https://github.com/Verkan39/omniport-app-digi-pravesh/blob/dev/views/user.py), [Omniport OAuth2 usage documentation](https://github.com/IMGIITRoorkee/omniport-docs/blob/master/docs/source/how_to/use_oauth2.rst), [app role and status configuration reference](https://github.com/IMGIITRoorkee/omniport-docs/blob/master/docs/source/references/config_files/app/config_yml.rst), [role status helper reference](https://github.com/IMGIITRoorkee/omniport-docs/blob/master/docs/source/references/formula_one/functions/if_role.rst), and the local analysis in `obs.md`.

### 5.2 Requested fields from OAuth

When registering the wallet OAuth application, the team will request the minimum person data fields needed for the credential claims below. Omniport maintainers review the app request; each user separately consents to the approved app accessing their data. The OAuth guide's `read write` parameter is not the list of person fields: the returned fields depend on the app's configured/approved data scopes.

The guide's example response uses nested, camelCase field names. Exact paths from that example are marked **Documented**. Candidate paths marked **Derived** follow the example's naming style applied to the model paths in the existing integration; they are planning names and will be checked against an actual OAuth response during development.

| Requested field / data | Candidate OAuth response path | Reason for requesting it | Basis |
|---|---|---|---|
| Student role and role status | `person.roles[].role`, `person.roles[].activeStatus` | Determine whether the person qualifies for a current Student credential. | Documented |
| Student enrolment number | `student.enrolmentNumber` | Identify the student's institute record and support existing entry-log identity. | Documented |
| Student degree / graduation type | `student.branch.degree.graduation[0]` | State the student's degree / UG-PG classification in the credential. | Derived from existing model path |
| Student branch | `student.branch.name` | Let amenity policies use the student's branch when needed. | Derived from existing model path |
| Student current year | `student.currentYear` | Let amenity policies use the student's current year when needed. | Derived from existing model path and example naming style |
| Student department | `student.department.name` | Include the department claim required by the assignment. | Derived candidate; validate against OAuth response |
| Faculty/Staff role and role status | `person.roles[].role`, `person.roles[].activeStatus` | Determine whether the person qualifies for a current Faculty/Staff credential. | Documented |
| Faculty/Staff department | `facultyMember.department.name` | State the person's department in the Faculty/Staff credential. | Derived from existing model path |
| Faculty/Staff designation | `facultyMember.designation` | Include the designation claim required by the assignment. | Derived candidate; validate against OAuth response |
| Residence / hostel name | `residentialInformation.residence.name` | Determine whether the person is a resident of the amenity's hostel. | Derived from existing model path |
| Residence room number | `residentialInformation.roomNumber` | Include the room number required by the assignment. | Derived candidate; validate against OAuth response |
| Full name | `person.fullName` | Preserve named entry-log and gatekeeper display where policy requires it. | Documented |
| Display picture | `person.displayPicture.url` | Obtain the image bytes from which the issuer creates the photo hash used by the verifier. | Derived from existing model path; verify access and response shape |

<!-- Some OAuth response paths above are derived from the example's nested camelCase naming style because the docs do not provide a complete field catalog. Validate all derived paths against the approved wallet OAuth response during development. -->

Credential validity (`iat` / `exp`) is set by the issuer and is not requested from OAuth. For the photo check, the issuer computes SHA-256 over the original image file bytes returned by Channel i, not over the URL or a resized display copy. The verifier caches those same source bytes and verifies the hash before rendering or resizing the photo. If the source image changes, the updated image and matching credential hash must be synchronized; retain the prior image version while unexpired credentials still refer to its hash.

Role taxonomy and handling of people with multiple roles will be kept open for now and examined during development using real OAuth responses and the Channel i kernel role catalog. The OAuth sample includes Student and Maintainer; the docs provide role status values `IS_ACTIVE`, `IS_INACTIVE`, `HAS_BEEN_ACTIVE`, and `WILL_BE_ACTIVE`, but do not enumerate every role.

## 6. Data, API, and implementation constraints

- **Mobile:** Flutter, Material 3, and **Riverpod** for app state and dependency wiring. `flutter_secure_storage` will hold credential data, `local_auth` will support biometrics, and a maintained QR scanner such as `mobile_scanner` will handle scanning. Platform channels or a maintained plugin will access non-exportable platform keys. Riverpod is selected for its lower ceremony around asynchronous app state and testable dependency overrides; `credential_core` remains independent of the state-management framework.
- **Backend:** Django and Django REST framework for issuance, renewal, revocation, Status List and JWKS endpoints, admin panel, and device-management web page.
- **Database:** PostgreSQL 15 or later. The backend will store as little personal data as possible and will not retain a copy of every credential's claims longer than necessary.
- **Background work:** Celery with Redis for Status List regeneration/signing, credential renewal, and processing synced entry logs.
- **Cryptography:** use established libraries, not custom cryptographic primitives. The project will use **ES256 (ECDSA over P-256 with SHA-256)** for issuer credential signatures and holder key-binding proofs. We choose ES256 because Android Keystore documents P-256 signing-key generation and Apple's Secure Enclave supports P-256 signing keys. Apple's Secure Enclave supports only NIST P-256 keys, so EdDSA (Ed25519) cannot use that hardware-backed signing facility. Android hardware backing varies by device and must be checked at runtime. The assignment also requires SHA-256 with a fresh random salt of at least 128 bits per disclosure. See [Android Keystore key generation](https://developer.android.com/reference/android/security/keystore/KeyGenParameterSpec) and [Apple Secure Enclave key protection](https://developer.apple.com/documentation/security/protecting-keys-with-the-secure-enclave).
- **Interoperability and review:** publish a sample credential, disclosures, and presentation as test vectors. `credential_core` verification tests will use these vectors.
- **Platforms:** Android is required. iOS support is expected but will not block evaluation if Mac access is unavailable.

## 7. Delivery plan from the assignment timeline

1. **Proposal, threat model, and wireframes — 15 November:** define features, data model, credential and presentation formats, threat responses, wireframes, and the keep/change/add plan for Digi Pravesh. This proposal is v1 of the proposal portion; the other checkpoint artifacts are separate work.
2. **Issuer backend and wallet — 5 December:** build issuance, renewal, public key and Status List endpoints, revocation, key rotation, admin panel, `credential_core` and test vectors, and the wallet's device key, credential storage, consent, and rotating QR. Wallet presentations must pass the shared verification tests.
3. **Digi Pravesh 2.0 — 28 December:** add continuous scanning, offline verification, policies, resident and visitor flows, photo check, result screens, offline log sync, admin dashboard, and migration mode.
4. **Final demo — 5 January:** provide release APKs for both apps and demonstrate the live gate evaluation scenarios on real devices, including airplane-mode verification and offline log synchronization.

The first proposal checkpoint date in the assignment has passed. This v1 records the intended scope; the team should confirm the current review expectations and implementation progress against the remaining dates.

## 8. Evaluation alignment

The planned MVP is intended to support the assignment's live evaluation: a resident accepted into the resident flow with only policy-required claims and a matching photo; another-hostel student routed to visitor entry; tampered, replayed, copied-to-another-phone, and expired presentations rejected; revoked credentials rejected after verifier synchronization; offline logs synced exactly once with correct occupancy; and old and new issuer keys both handled across rotation and credential expiry.

