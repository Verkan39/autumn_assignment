# Wallet ERD data dictionary

This file briefly describes the Wallet-side tables and fields shown in the Wallet ER diagram on Page 2 of the Lucid document.

The holder-key enrollment is separate from the OAuth login session. Reuse the key across normal logins, and replace it only when the user changes devices.

`PK` = primary key; `FK` = foreign key; `AK` = alternate/unique key. Fields marked optional may be null.

## Person

Represents a person who has enrolled in the Channel i Wallet.

| Field | Key | Description |
|---|---|---|
| `id` | PK | Internal identifier for the wallet person record. |
| `channel_i_subject` | AK | Provisional name for the external account identifier; map it from Omniport OAuth’s `userId` and confirm its uniqueness/stability. |
| `created_at` | — | Time the wallet person record was created on the person’s first successful Channel i authentication. |

## HolderKeyEnrollment

Represents a person’s holder-key enrollment on a device; the design permits only one active enrollment per person while retaining revoked enrollments as history.

| Field | Key | Description |
|---|---|---|
| `id` | PK | Internal identifier for this holder-key enrollment. |
| `person_id` | FK → Person | Person who owns this holder-key enrollment. |
| `platform` | — | Device platform, such as Android or iOS. |
| `public_jwk` | — | Public holder key in JWK format; the private key stays on the device. |
| `status` | — | Current enrollment state, such as active or revoked. |
| `registered_at` | — | Time the device enrollment was registered. |
| `last_seen_at` | — | Most recent time the wallet or backend observed this enrollment. |
| `revoked_at` | — | Time the enrollment was revoked, if applicable. |

## Credential

Stores issuer and lifecycle metadata for a credential held by a person and bound to a device key.

| Field | Key | Description |
|---|---|---|
| `id` | PK | Internal identifier for the credential record. |
| `person_id` | FK → Person | Credential holder. |
| `holder_key_enrollment_id` | FK → HolderKeyEnrollment | Holder-key enrollment to which the credential is bound. |
| `issuer_kid` | FK → IssuerSigningKey | Issuer key ID that signed the credential. |
| `credential_type` | — | Category of credential, such as student, staff, or residence. |
| `jti` | AK | Unique identifier for the issued credential. |
| `issued_at` | — | Time the credential was issued. |
| `expires_at` | — | Time after which the credential is no longer valid. |
| `status_list_id` | FK → StatusList | Status list containing this credential’s status bit. |
| `status_list_index` | — | This credential’s bit position in that status list; unique together with `status_list_id`. |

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

Represents a published credential revocation list.

| Field | Key | Description |
|---|---|---|
| `id` | PK | Internal identifier for the status-list record. |
| `uri` | AK | Unique URI verifiers use to retrieve the status list. |
| `issuer_kid` | FK → IssuerSigningKey | Issuer key associated with the status list. |
| `version` | — | Monotonically increasing list version. |
| `compressed_bitstring` | — | Signed list of status bits; each credential has a slot, with `0` for not revoked and `1` for revoked. |
| `token_digest` | — | Digest used to identify or check the published status-list token. |
| `issued_at` | — | Time this status-list version was signed (the token's `iat`). Verifiers reject a list more than 24 hours after this time, so the issuer re-signs at least hourly. |
| `ttl_seconds` | — | Cache lifetime advertised for this list version. |

## CredentialRevocation

Stores a row only when a credential has been revoked; unrevoked credentials have no row here.

| Field | Key | Description |
|---|---|---|
| `credential_id` | PK, FK → Credential | Credential being revoked; its primary-key status permits at most one revocation row per credential. |
| `revoked_at` | — | Time the credential was revoked. |

The database stores status-list positions on `Credential` and stores rows in `CredentialRevocation` only for revoked credentials. The published signed bitstring still has a slot for every credential, because verifiers check the credential’s index against the list.

## Constraints to enforce in the database

- Enforce at most one active `HolderKeyEnrollment` per `Person`, while allowing revoked enrollments to remain for history.
- Enforce uniqueness of (`status_list_id`, `status_list_index`) on `Credential` so two credentials cannot share a bit position in the same status list.
- Confirm Omniport’s `userId` uniqueness and stability before finalizing the `channel_i_subject` field name and constraint.

## OAuth login session

OAuth access and refresh tokens are app-managed session state, stored securely on the device; they are not represented as a table in this Wallet ERD. On app relaunch, the wallet resumes the existing sign-in or refreshes its access token, then uses the same holder key. Logging out revokes the OAuth tokens; it does not automatically rotate the holder key. Replace the holder key only when the user changes devices.

## Holder-key proof and replacement

To confirm that the active holder key is still available, the backend sends the wallet a short-lived, one-time challenge bound to the person and the verification purpose. The wallet signs it with the enrolled private key, and the backend verifies the signature against the active `HolderKeyEnrollment.public_jwk`. If a public key is presented for comparison, the backend computes its RFC 7638 SHA-256 JWK thumbprint on demand and compares it with a thumbprint computed from the stored JWK (`credential_core` provides the same computation as `jwkThumbprint`); no thumbprint column is stored. A missing key or a different key starts a verified device-replacement flow; it must not silently replace the active key. The challenge is temporary protocol state, so this ERD does not model it as a durable table.
