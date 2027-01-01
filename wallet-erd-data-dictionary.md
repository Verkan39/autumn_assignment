# Wallet ERD data dictionary

This file briefly describes the Wallet-side tables and fields shown in the Wallet ER diagram. The diagram is imported from the backend's migrated database schema, so it uses the database table names (for example `issuance_credential` for `Credential`) and shows the seeded Channel i `datasource_*` tables alongside.

The holder-key enrollment is separate from the OAuth login session, but each session is linked to the one phone that uses it. Reuse the key across normal logins, and replace it only when the user changes phones.

`PK` = primary key; `FK` = foreign key; `AK` = alternate/unique key. Fields marked optional may be null.

## Person

Represents a person who has enrolled in the Channel i Wallet.

| Field | Key | Description |
|---|---|---|
| `id` | PK | Internal identifier for the wallet person record. |
| `channel_i_subject` | AK | Provisional name for the external account identifier; map it from Omniport OAuth’s `userId` and confirm its uniqueness/stability. |
| `created_at` | — | Time the wallet person record was created on the person’s first successful Channel i authentication. |

## WalletSession

A wallet API session created when sign-in completes. Only the hash of the bearer token is stored.

| Field | Key | Description |
|---|---|---|
| `id` | PK | Internal identifier for the session. |
| `person_id` | FK → Person | Person the session belongs to. |
| `enrollment_id` | FK → HolderKeyEnrollment | The phone using this session: set when that phone enrols or re-links its key with this session. Credential sync works only with this device, never with "the person's device", so a signed-in phone that has not enrolled gets nothing. Optional. |
| `token_hash` | AK | SHA-256 of the bearer token; the raw token is shown to the wallet once and never stored. |
| `created_at` | — | Time the session was created. |
| `expires_at` | — | Fixed expiry, 30 days after creation; use does not extend it. |
| `revoked_at` | — | Time the session was revoked, if applicable. |
| `revoke_reason` | — | Why it ended: `logout`, `admin`, `device_replaced` (the wallet moved to another phone), `device_revoked`, or `not_eligible`. The old phone is told this reason on its next request, so it can explain what happened. |
| `last_seen_at` | — | Most recent API use, for monitoring. |

## HolderKeyEnrollment

Represents a person’s holder-key enrollment on a device; the design permits only one active enrollment per person while retaining revoked enrollments as history.

| Field | Key | Description |
|---|---|---|
| `id` | PK | Internal identifier for this holder-key enrollment. |
| `person_id` | FK → Person | Person who owns this holder-key enrollment. |
| `platform` | — | Device platform, such as Android or iOS. |
| `public_jwk` | — | Public holder key in JWK format (`kty`, `crv`, `x`, `y`); the private key stays on the device. |
| `key_thumbprint` | AK | RFC 7638 thumbprint of `public_jwk`. Unique across all enrollments, including revoked ones, so a key can be enrolled only once, ever. |
| `status` | — | `active` or `revoked`. |
| `registered_at` | — | Time the device enrollment was registered. |
| `last_seen_at` | — | Most recent time the wallet or backend observed this enrollment. |
| `revoked_at` | — | Time the enrollment was revoked, if applicable. |
| `revoke_reason` | — | Why the enrollment was revoked, such as a lost phone or "Replaced by a new phone". |
| `replaced_by` | FK → HolderKeyEnrollment | The phone that took over when the person moved their wallet; empty otherwise. It is the audit trail of phone moves and drives the 24-hour limit. Optional. |
| `attestation_verified` | — | Whether the Android attestation chain checked out (pinned Google root, valid signatures, not revoked, same key as the proof, matching challenge, EC P-256 signing key). |
| `attestation_security_level` | — | Proven key protection: `strongbox`, `trusted_environment`, `software`, or `unknown` (not proven). |
| `attestation_details` | — | The full attestation result: whether the key was generated on the device, whether the genuine wallet app created it, verified-boot and bootloader state, whether each use needs user authentication, and any problems. |
| `attestation_chain` | — | The certificate chain sent at enrollment, kept for audit; it contains no personal data. |

## Credential

Stores issuer and lifecycle metadata for a credential held by a person and bound to a device key.

| Field | Key | Description |
|---|---|---|
| `id` | PK | Internal identifier for the credential record. |
| `person_id` | FK → Person | Credential holder. |
| `enrollment_id` | FK → HolderKeyEnrollment | Holder-key enrollment to which the credential is bound. |
| `issuer_kid` | FK → IssuerSigningKey | Issuer key ID that signed the credential. |
| `credential_type` | — | Category of credential: student, facultyStaff, or residence. |
| `slot` | — | Which of the person's credentials this is: `student`, `residence`, or `facultyStaff:<role>` (a person with two staff roles has two). Renewal and change detection work per slot. |
| `jti` | AK | Unique identifier for the issued credential. |
| `issued_at` | — | Time the credential was issued. |
| `expires_at` | — | Time after which the credential is no longer valid (30 days after issuance). |
| `status_list_id` | FK → StatusList | Status list containing this credential’s status bit. |
| `status_list_index` | — | This credential’s randomly chosen bit position in that status list. |
| `slot_released` | — | Set 7 days after the credential expires, when its status-list slot may be reused. |
| `claims_mac` | — | HMAC-SHA256 of the slot and its claims under a server key. It detects changed data without storing any claim value. |

## IssuerSigningKey

Tracks issuer signing keys and their publication and retirement lifecycle. The signing algorithm is configured globally (ES256), so it is not stored per key. Only public key material is stored; the private key stays in AWS KMS in production or in a local key file outside the repository during development.

| Field | Key | Description |
|---|---|---|
| `kid` | PK | Key identifier referenced by credentials and verifier key sets. It is the RFC 7638 thumbprint of `public_jwk`, checked whenever the row is saved. |
| `backend` | — | Where the private key lives: `kms` (production) or `local` (development key file). |
| `key_ref` | — | The KMS key ARN, or the development key's file name inside the configured key directory. Never private key material. |
| `public_jwk` | — | Public key verifiers use to check issuer signatures; exactly `kty`, `crv`, `x`, and `y`. |
| `state` | — | `staged` (published in JWKS, not yet signing), `active` (signs new credentials and Status Lists), `retiring` (no longer signs, still published until its credentials expire), `retired` (unpublished), or `compromised` (unpublished immediately). |
| `created_at` | — | Time the key was registered. A key is staged on registration, so this is also when its public key first appears in JWKS. |
| `activated_at` | — | Time the key became active, if it has. |
| `retired_at` | — | Time the key was retired, if applicable. |

The database allows at most one `active` key (a partial unique index on `state`).

## StatusList

Represents a published credential revocation list. Only the latest signed version is stored; each publish is logged.

| Field | Key | Description |
|---|---|---|
| `id` | PK | Internal identifier for the status-list record. |
| `uri` | AK | Unique URI verifiers use to retrieve the status list. |
| `size` | — | Number of one-bit slots: 1,048,576 (2^20). One list serves the whole campus; see the capacity section of the credential format document. |
| `issuer_kid` | FK → IssuerSigningKey | Issuer key that signed the latest version. |
| `created_at` | — | Time the status-list record was created. |
| `version` | — | Increases by one on every signature, including hourly re-signs. |
| `token` | — | The latest signed `statuslist+jwt`, carrying the compressed bitstring; each credential slot is `0` for not revoked and `1` for revoked. Served as-is at `uri`. |
| `token_digest` | — | SHA-256 of the token, used as the HTTP `ETag`. |
| `revoked_count` | — | Bits set to `1` in the latest version, for monitoring. |
| `issued_at` | — | Time this status-list version was signed (the token's `iat`). Verifiers reject a list more than 24 hours after this time, so the issuer re-signs at least hourly. |
| `ttl_seconds` | — | Cache lifetime advertised for this list version. |

## CredentialRevocation

Stores a row only when a credential has been revoked; unrevoked credentials have no row here.

| Field | Key | Description |
|---|---|---|
| `credential_id` | PK, FK → Credential | Credential being revoked; its primary-key status permits at most one revocation row per credential. |
| `revoked_at` | — | Time the credential was revoked. |
| `reason` | — | `admin`, `data_changed`, `no_longer_eligible`, `device_revoked`, or `device_replaced` (the wallet moved to another phone). |
| `revoked_by` | — | Who revoked it: `system` or the admin's account. |

The database stores status-list positions on `Credential` and stores rows in `CredentialRevocation` only for revoked credentials. The published signed bitstring still has a slot for every credential, because verifiers check the credential’s index against the list.

## Constraints to enforce in the database

- Enforce at most one active `HolderKeyEnrollment` per `Person`, while allowing revoked enrollments to remain for history.
- Enforce uniqueness of `HolderKeyEnrollment.key_thumbprint` across all enrollments, so one device key can never be enrolled twice or to two people.
- Enforce uniqueness of `WalletSession.token_hash`.
- Move a wallet to a new phone in one transaction: revoke the old enrollment and its credentials, end the person's other sessions, and create the new enrollment, so a failure leaves the old phone untouched.
- Enforce uniqueness of (`status_list_id`, `status_list_index`) on `Credential` among credentials whose slot is not released, so two credentials never hold the same bit position at the same time while a released slot can be reused.
- Confirm Omniport’s `userId` uniqueness and stability before finalizing the `channel_i_subject` field name and constraint.

## Sign-in and sessions

Sign-in runs in the system browser with PKCE. The browser step identifies the person (Channel i OAuth, or a seeded test picker), and the wallet exchanges a single-use, 60-second login code for a `WalletSession` token, which it keeps in secure storage. Login codes and PKCE state are temporary protocol state held in the cache, not tables. On app relaunch the wallet reuses its session and the same holder key; when the session expires it signs in again and re-links its existing key to the new session by sending it through enrolment (no new attestation is needed). Logging out revokes the session; it does not rotate the holder key. Replace the holder key only when the user changes devices or the key is lost.

## Holder-key enrollment and replacement

To enroll, the wallet requests a single-use challenge tied to its session, generates its key (on Android, with that challenge as the attestation challenge), and sends a self-signed `enrol+jwt` proof of possession together with the attestation chain. The backend verifies the proof, evaluates the attestation, and stores the public key with its RFC 7638 thumbprint (`credential_core` provides the same computation as `jwkThumbprint`). The challenge is temporary protocol state in the cache, not a table.

A person has at most one active enrollment. A reinstall, cleared app data, or a factory reset creates a new key and therefore counts as a new phone. Retrying with the same key returns the existing enrollment and links it to the session. A key that was ever enrolled, even on a revoked device, cannot be enrolled again.

## Changing phones

The Channel i sign-in is the proof that a person owns the phone they sign in on, so a person moves their wallet to a new phone themselves:

1. The new phone signs in. The wallet home response shows that another phone holds the wallet.
2. The app asks: "Move your wallet to this phone? It will stop working on your other phone."
3. On yes, the app enrols a new key with `replace_existing`. In one transaction the backend revokes the old enrollment (setting `replaced_by`), revokes its credentials with reason `device_replaced`, ends every other session of the person with reason `device_replaced`, and enrols the new key. The Status List is re-published about 10 seconds later, and the new phone syncs fresh credentials.
4. The old phone's next request gets `session_ended` with reason `device_replaced`. It deletes its credentials and key and shows: "Your wallet was moved to another phone. If this wasn't you, change your Channel i password and contact the admin."

Guards: the sign-in must be less than 10 minutes old, the Channel i sign-in asks for the password again instead of reusing a signed-in browser, and a person can move at most once per 24 hours (an admin removing a phone does not count). Without `replace_existing`, enrolment is refused and names the active phone, so a phone never takes over silently. An admin can still revoke a lost phone directly. The risk that remains, a stolen Channel i password, is in the threat model.
