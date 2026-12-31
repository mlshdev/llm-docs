> Pinned source for Vast.ai main: [api-reference/openapi.yaml#post /api/v0/auth/apikeys](https://github.com/vast-ai/docs/blob/a474815157c776d52cdc74bbb490eccfbaae6d02/api-reference/openapi.yaml%23post%20/api/v0/auth/apikeys)
> Canonical documentation: https://docs.vast.ai/api-reference/accounts/create-api-key

# create api-key

`POST /api/v0/auth/apikeys`

Creates a new API key with specified permissions for the authenticated user.

CLI Usage: `vastai create api-key --name <name> --permission_file <permissions_file> [--key_params <params>]`

**Authentication:** `BearerAuth`

**Request body** (required)

- Media type: `application/json`
  - Schema (object)
    - `name` (required; string): Name for the API key
      - Example: `read-only-key`
    - `permissions` (object): The permission tree: `api`, then categories, optionally routes, methods and constraints. See [Permissions](https://docs.vast.ai/api-reference/permissions). Omit it to give the key your own permissions.
      - Example: `{"api":{"instance_write":{"api.instance":{"PUT":{"constraints":{"id":{"eq":1227},"state":{"eq":"stopped"},"label":{"eq":null}}}}}}}`
    - `key_params` (object): Optional wildcard parameters for advanced keys
      - Example: `{"ip_whitelist":["1.2.3.4"]}`

**Responses**

- `200`: API key created successfully
  - Media type: `application/json`
    - Schema (object)
      - `id` (integer): The ID of the created API key
        - Example: `12345`
      - `key` (string): The newly generated API key
        - Example: `vast-123456789abcdef`
      - `permissions`
        - anyOf:
          - `variant 1` (boolean): False when permissions are disabled
            - Example: `false`
          - `variant 2` (object): The permissions stored for the key. `*` holds the default routes every key gets (see [What Every Key Can Do](https://docs.vast.ai/api-reference/permissions#what-every-key-can-do)).
            - Example: `{"api":{"*":{"api.auth.apikeys":{"GET":{}},"api.auth.sessions":{"GET":{}},"api.ssh.keys":{},"api.users.current":{"GET":{}},"api.users.root":{"GET":{}},"api.users.crisp-identity":{"GET":{}},"api.user.save_context":{"PUT":{}},"api.user.verify-email":{"POST":{}},"api.user.created_templates":{"GET":{}},"api.team":{"POST":{}},"api.template":{"GET":{}},"api.template.params":{"GET":{}},"api.template_v1":{"GET":{}},"api.instances":{"GET":{}},"api.instances_v1":{"GET":{}},"api.instances.count":{"GET":{}},"api.hubspot.newsletters":{"GET":{}}},"instance_write":{"api.instance":{"PUT":{"constraints":{"id":{"eq":1227},"state":{"eq":"stopped"},"label":{"eq":null}}}}}}}`
- `400`: Bad Request
  - Media type: `application/json`
    - Schema (object)
      - `success` (boolean)
        - Example: `false`
      - `error` (string; enum: `invalid_permissions`, `missing_permissions`)
      - `msg` (string)
        - Example: `Invalid permission format`
- `401`: Unauthorized
  - Media type: `application/json`
    - Schema (object)
      - `success` (boolean)
        - Example: `false`
      - `msg` (string)
        - Example: `Unauthorized`
- `429`: Too Many Requests
  - Media type: `application/json`
    - Schema (object)
      - `detail` (string)
        - Example: `API requests too frequent endpoint threshold=2.0`
