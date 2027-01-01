# DigiPravesh 2.0 ERD data dictionary

This file briefly describes the DigiPravesh-side tables and fields shown in the DigiPravesh 2.0 ER diagram on Page 2 of the Lucid document.

`PK` = primary key; `FK` = foreign key; `AK` = alternate/unique key. Fields marked optional may be null.

## Person

Represents a person authenticated through Channel i who may receive one or more staff roles for specific amenities. This DigiPravesh-side record follows the Wallet `Person` fields but remains within DigiPravesh's data boundary.

| Field | Key | Description |
|---|---|---|
| `id` | PK | Internal identifier for the DigiPravesh person record. |
| `channel_i_subject` | AK | Required, unique Channel i account identifier mapped from the OAuth identity response; confirm that Omniport `userId` is stable and unique. |
| `created_at` | — | Time this DigiPravesh person row was created; an operator may pre-provision it before the person's first OAuth sign-in. |

## Amenity

Represents a gate, facility, residence, or other place where DigiPravesh verifies access.

| Field | Key | Description |
|---|---|---|
| `id` | PK | Internal identifier for the amenity. |
| `code` | AK | Unique short code used to identify the amenity. |
| `name` | — | Display name of the amenity. |
| `kind` | — | Category of amenity, such as a gate or residence. |
| `is_active` | — | Whether the amenity is currently available for verification. |
| `created_at` | — | Time the amenity record was created. |

## AmenityMembership

Assigns a person a role, such as administrator or gatekeeper, for a specific amenity.

| Field | Key | Description |
|---|---|---|
| `id` | PK | Internal identifier for the staff membership. |
| `person_id` | FK → Person | Person assigned to the amenity. |
| `amenity_id` | FK → Amenity | Amenity where the staff member has access. |
| `role` | — | Staff role, such as gatekeeper or administrator. |
| `is_active` | — | Whether this staff assignment is currently active. |
| `created_at` | — | Time the staff membership was created. |

## AmenityPolicy

Stores versioned rules for which claims and resident or visitor conditions an amenity accepts.

| Field | Key | Description |
|---|---|---|
| `id` | PK | Internal identifier for the policy record. |
| `amenity_id` | FK → Amenity | Amenity governed by this policy. |
| `version` | — | Policy version used by verifier devices when evaluating presentations. |
| `required_claims_json` | — | Claims the verifier must request or check under this policy. |
| `resident_rules_json` | — | Rules for resident access. |
| `visitor_rules_json` | — | Rules for visitor access. |
| `is_active` | — | Whether this is an active policy version. |
| `updated_at` | — | Time this policy version was last updated. |

## StaffSession

Tracks the DigiPravesh app-session token issued after Channel i OAuth authentication and a successful amenity-role check; this is separate from the Channel i OAuth token.

| Field | Key | Description |
|---|---|---|
| `id` | PK | Internal identifier for the staff session. |
| `membership_id` | FK → AmenityMembership | Staff membership authorizing this session. |
| `token_hash` | AK | Unique hash of the session token; store the hash rather than the raw token. |
| `created_at` | — | Time the staff session began. |
| `expires_at` | — | Absolute session expiry, set to exactly 12 hours after session creation; there is no inactivity timeout. |
| `revoked_at` | — | Time the session was revoked, if applicable. |
| `last_seen_at` | — | Most recent activity recorded for monitoring; it does not extend or shorten the 12-hour session lifetime. |

## VerifierDevice

Represents a registered phone or tablet running DigiPravesh verification for an amenity.

| Field | Key | Description |
|---|---|---|
| `id` | PK | Internal identifier for the verifier device registration. |
| `amenity_id` | FK → Amenity | Amenity where this verifier device is registered. |
| `registered_by_person_id` | FK → Person | Person who registered the device, if known. |
| `device_thumbprint` | AK | Unique RFC 7638 thumbprint identifying the verifier device key. |
| `status` | — | Whether the verifier device is active, disabled, or revoked. |
| `last_sync_at` | — | Time the device last synchronized its verifier data. |
| `last_jwks_ack_kid` | — | Issuer key ID most recently acknowledged by this verifier. |
| `status_list_version` | — | Status List version the verifier most recently acknowledged or cached. |
| `policy_version` | — | Amenity policy version the verifier most recently acknowledged or cached. |

## Visit

Records an entry visit at an amenity, including optional external holder and host references.

| Field | Key | Description |
|---|---|---|
| `id` | PK | Internal identifier for the visit. |
| `amenity_id` | FK → Amenity | Amenity where the visit occurs. |
| `holder_subject_ref` | — | Optional external reference for the presented holder, derived only from claims the amenity policy requires; it is not a Wallet database foreign key and must not be the credential `jti`, the holder's device key (`cnf.jwk`) or its thumbprint, or the Status List index. |
| `host_subject_ref` | — | Optional external reference for the host; it is not a Wallet database foreign key. |
| `opened_by_device_id` | FK → VerifierDevice | Verifier device that opened the visit. |
| `opened_by_session_id` | FK → StaffSession | Authenticated staff session that opened the visit; its membership identifies the person, role, and amenity. |
| `purpose` | — | Optional stated purpose of the visit. |
| `state` | — | Current visit state, such as open or closed. |
| `entered_at` | — | Time the visit began. |
| `exited_at` | — | Time the visit ended, if recorded. |

## EntryLog

Stores an individual QR scan or entry/exit verification event, including rejected scans.

| Field | Key | Description |
|---|---|---|
| `id` | PK | Internal identifier for the log record. |
| `visit_id` | FK → Visit | Visit associated with the event, if one was created. |
| `verifier_device_id` | FK → VerifierDevice | Device that recorded the scan event. |
| `staff_session_id` | FK → StaffSession | Authenticated staff session that recorded the scan; its membership identifies the person, role, and amenity. |
| `event_id` | AK | Unique event identifier used to avoid duplicate processing during synchronization. |
| `event_type` | — | Kind of event, such as entry or exit. |
| `qr_type` | — | QR or presentation format that was scanned. |
| `verification_result` | — | Outcome of verification, such as accepted or rejected. |
| `failure_reason` | — | Reason for rejection, if applicable. |
| `claim_summary_json` | — | Optional minimal summary of verified claims relevant to the decision. It must not contain the credential `jti`, the holder's device key (`cnf.jwk`) or its thumbprint, or the Status List index, so scan logs cannot be used to link a holder's presentations. |
| `occurred_at` | — | Time the event occurred on the verifier device. |
| `synced_at` | — | Time the event reached the backend, if synchronized. |

## TrustedIssuerKeyCache

Stores issuer public keys cached by a verifier device for online or offline credential verification.

| Field | Key | Description |
|---|---|---|
| `id` | PK | Internal identifier for the cached issuer key record. |
| `verifier_device_id` | FK → VerifierDevice | Verifier device holding this cached key. |
| `issuer_kid` | — | Issuer key ID used to match credentials to this public key. |
| `public_jwk` | — | Public key used to verify issuer signatures; it contains no private key. |
| `algorithm` | — | Algorithm metadata used with the configured verification allowlist. |
| `synced_at` | — | Time this key was fetched and validated. |
| `revoked_at` | — | Time the key was marked revoked, if applicable. |

## StatusListCache

Stores a signed Status List snapshot cached by a verifier device for credential revocation checks.

| Field | Key | Description |
|---|---|---|
| `id` | PK | Internal identifier for the cached Status List record. |
| `verifier_device_id` | FK → VerifierDevice | Verifier device holding this list snapshot. |
| `uri` | — | URI identifying the Status List. |
| `version` | — | Version of the cached list. |
| `compressed_bitstring` | — | Compressed status bits used to check credential indexes. |
| `token_digest` | — | Digest identifying or validating the cached Status List token. |
| `issued_at` | — | Time the issuer signed this list version (the token's `iat`); the verifier treats the list as stale more than 24 hours after this time. |
| `ttl_seconds` | — | Cache lifetime advertised for this list version. |
| `synced_at` | — | Time this snapshot was fetched and validated by the verifier. |

## Model boundaries

- Preserve the DigiPravesh 1.0 sign-in and authorization sequence: Channel i OAuth authenticates the staff member, the backend maps the returned identity to `Person`, checks their Admin or Gatekeeper assignment for the amenity, and returns a DigiPravesh app-session token for subsequent API requests. `AmenityMembership.role` represents those amenity-scoped assignments, and `StaffSession` tracks the app token lifecycle.
- For 2.0, keep that sequence while giving app sessions a fixed 12-hour lifetime and revocation; store only the token hash in `StaffSession.token_hash`. A new successful sign-in creates a new session. No inactivity timeout is applied. OAuth access tokens and short-lived login state are separate from the DigiPravesh app session.
- Planned MVP provisioning and write constraint: only designated central operators through authenticated Django admin may create, edit, or deactivate `AmenityMembership`. Verifier/mobile APIs can read memberships for authorization but must expose no membership-write operation; direct production database writes are restricted to controlled operations. This is an application access-control rule, not a SQL `CHECK` constraint: the database cannot distinguish Django admin from another Django code path using the same database credentials. Enforce it with Django admin permissions, no membership mutation API, and restricted production DB credentials/operations. The operator searches by institutional employee ID, resolves it through an approved directory lookup to the stable Channel i OAuth subject, creates `Person` if absent, then creates or deactivates the amenity-specific membership. The database generates `Person.id`; on first OAuth sign-in DigiPravesh matches the verified subject and checks the pre-existing membership. Without a matching active membership, access is denied; sign-in never grants a role. Bootstrap the first operator through a controlled deployment procedure. Confirm the identifier mapping and directory lookup; grant/revocation audit fields still need an implementation decision.
- DigiPravesh `Person` has the same identity fields as Wallet `Person`, but the ERDs describe separate application data boundaries; this does not imply a cross-application foreign key.
- Visits store optional external holder and host references rather than foreign keys to Wallet’s `Person` table.
- Visits and scan logs retain both verifier-device attribution and staff-session attribution; the session's membership provides the authorized staff identity, role, and amenity.
- Verifier key and Status List caches let DigiPravesh validate presentations offline under the configured freshness rules.
