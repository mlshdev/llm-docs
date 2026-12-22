> Pinned source for Vast.ai main: [api-reference/openapi.yaml#put /api/v0/commands/transfer_credit](https://github.com/vast-ai/docs/blob/0915f9d70308cc48e7d15fffee10fb99d78c7bac/api-reference/openapi.yaml%23put%20/api/v0/commands/transfer_credit)
> Canonical documentation: https://docs.vast.ai/api-reference/accounts/transfer-credit

# transfer credit

`PUT /api/v0/commands/transfer_credit`

Transfers specified amount of credits from the authenticated user's account to another user's account.

The recipient can be specified by either email address or user ID.

A parent account can also move unused credit back from one of its sub-accounts: set `sender` to the
sub-account's id and `recipient` to yourself. Use `GET /api/v0/subaccounts/` to see each sub-account's
remaining `credit`.

Set `idempotency_key` to make a retry safe: a retry with the same key and the same arguments returns the
first response and moves no credit. Keys are kept for 7 days.

CLI Usage: `vastai transfer credit <recipient_email> <amount>`, or
`vastai transfer credit --from <subaccount_id> --recipient me --amount <amount> --idempotency-key <key>`

**Authentication:** `BearerAuth`

**Request body** (required)

- Media type: `application/json`
  - Schema (object)
    - `recipient` (required; string): Email address or user ID of the recipient
      - Example: `user@example.com`
    - `amount` (required; number; format: float; minimum: `0.01`): Amount of credits to transfer (must be positive)
      - Example: `100`
    - `client_id` (string): Client identifier (usually "me")
      - Example: `me`
    - `sender` (string): Optional. Absent or "me": you send. The numeric id of one of your sub-accounts: credit moves from it to you (the recipient must be you).
      - Example: `me`
    - `idempotency_key` (string; minimum length: `1`; maximum length: `128`; pattern: `^[A-Za-z0-9._:-]+$`): Optional, 1 to 128 characters of A-Z, a-z, 0-9, ".", "\_", ":" and "-". A retry with the same key and arguments returns the first response and moves no credit; the same key with other arguments is a 409.
      - Example: `payroll-2026-11-27-researcher-7`
    - `apikey_id` (string): Optional API key identifier for audit logging

**Responses**

- `200`: Transfer completed successfully
  - Media type: `application/json`
    - Schema (object)
      - `success` (boolean)
        - Example: `true`
- `400`: Bad Request
  - Media type: `application/json`
    - Schema (object)
      - `success` (boolean)
        - Example: `false`
      - `error` (string; enum: `invalid_args`, `invalid_params`, `invalid_recipient`, `insufficient_balance`)
      - `msg` (string)
        - Example: `Invalid amount`
- `401`: Unauthorized
  - Media type: `application/json`
    - Schema (object)
      - `success` (boolean)
        - Example: `false`
      - `error` (string)
      - `msg` (string)
- `403`: Forbidden, when `sender` is set: `not_your_subaccount`, sender is not one of your sub-accounts; `sender_frozen`, the sub-account cannot transfer credit; `no_overrides`, a key acting as another account
  - Media type: `application/json`
    - Schema (object)
      - `success` (boolean)
        - Example: `false`
      - `error` (string; enum: `not_your_subaccount`, `sender_frozen`, `no_overrides`)
      - `msg` (string)
        - Example: `sender must be one of your sub-accounts`
- `409`: Conflict: `idempotency_key_reused`, the key was already used with different arguments; `idempotency_key_busy`, the first request with this key is still running, so retry
  - Media type: `application/json`
    - Schema (object)
      - `success` (boolean)
        - Example: `false`
      - `error` (string; enum: `idempotency_key_reused`, `idempotency_key_busy`)
      - `msg` (string)
        - Example: `Retry the request.`
- `429`: Too Many Requests
  - Media type: `application/json`
    - Schema (object)
      - `detail` (string)
        - Example: `API requests too frequent endpoint threshold=2.5`
