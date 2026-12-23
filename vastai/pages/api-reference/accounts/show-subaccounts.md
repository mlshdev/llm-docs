> Pinned source for Vast.ai main: [api-reference/openapi.yaml#get /api/v0/subaccounts](https://github.com/vast-ai/docs/blob/47e077a738c87be15563ec4fcf4ea3ca81a0e0e1/api-reference/openapi.yaml%23get%20/api/v0/subaccounts)
> Canonical documentation: https://docs.vast.ai/api-reference/accounts/show-subaccounts

# show subaccounts

`GET /api/v0/subaccounts`

Retrieve a list of subaccounts associated with the authenticated user's account, with each one's remaining
credit, any amount owed and its lifetime spend. A parent funds a subaccount with `transfer_credit` and moves
unused credit back with `transfer_credit`'s `sender`.

CLI Usage: `vastai show subaccounts`

**Authentication:** `BearerAuth`

**Responses**

- `200`: A list of subaccounts.
  - Media type: `application/json`
    - Schema (object)
      - `users` (array)
        - `items` (object)
          - `id` (integer): The unique identifier of the subaccount.
          - `email` (string): The subaccount's email.
          - `credit` (number): Remaining credit in USD, what the subaccount can still spend: transfer\_credit adds to it, and a parent's pull-back (sender) takes from it.
          - `balance` (number): Amount owed after the subaccount's credit is applied, in USD. 0, or negative when charges exceed its credit.
          - `total_spend` (number): Lifetime balance movement in USD, excluding referral earnings: grows more negative as the subaccount is charged.
          - `parent_id` (integer): The ID of the parent account.
          - `key_id` (integer): The API key ID associated with the subaccount.
          - `created_at` (string; format: date-time): The timestamp when the subaccount was created.
          - `deleted_at` (format: date-time; nullable): The timestamp when the subaccount was deleted, if applicable.
      - `msg` (string): Optional warning when some subaccounts' derived keys could not be returned.
- `401`: Unauthorized access due to invalid or missing authentication token.
  - Media type: `application/json`
    - Schema (object)
      - `success` (boolean)
        - Example: `false`
      - `error` (string)
      - `msg` (string)
- `429`: Too Many Requests
  - Media type: `application/json`
    - Schema (object)
      - `detail` (string)
        - Example: `API requests too frequent endpoint threshold=2.1`
