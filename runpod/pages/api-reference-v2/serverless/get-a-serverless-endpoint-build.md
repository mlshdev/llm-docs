> Pinned source for Runpod main: [api-reference-v2/serverless/get-a-serverless-endpoint-build.mdx](https://github.com/runpod/docs/blob/0772c9595262d8bca9b68a3a55c7f7742cccaccf/api-reference-v2/serverless/get-a-serverless-endpoint-build.mdx)
> Canonical documentation: https://docs.runpod.io/api-reference-v2/serverless/get-a-serverless-endpoint-build

# Get A Serverless Endpoint Build

Retrieve a single GitHub build for a Runpod Serverless endpoint by its build ID, returning that build regardless of how old it is.

`GET /v2/serverless/{id}/builds/{buildId}`

**Get a serverless endpoint build**

Returns one of the endpoint's GitHub builds by id, regardless of age —
no need to page through `GET /v2/serverless/{id}/builds` to reach it.

**Authentication:** `bearerAuth`

**Parameters**

- `id` (path; required; string): Serverless endpoint identifier
  - Example: `ep_abc123`
- `buildId` (path; required; string): GitHub build identifier (from GET /v2/serverless/{id}/builds or a release's `buildId`)
  - Example: `build_abc123`

**Responses**

- `200`: OK
  - Header `RateLimit` (string): Live quota state for the caller, per the IETF ratelimit-headers draft.
  - Header `RateLimit-Policy` (string): The quota policy behind `RateLimit`, per the IETF ratelimit-headers draft.
  - Media type: `application/json`
    - Schema (object)
      - `id` (required; string)
      - `status` (required; string; enum: `PENDING`, `BUILDING`, `UPLOADING`, `TESTING`, `COMPLETED`, `FAILED`, `CANCELLED`, `TEST_FAILED`): GitHub build lifecycle state. `COMPLETED`, `FAILED`, `CANCELLED`, and `TEST_FAILED` are terminal; `PENDING`, `BUILDING`, `UPLOADING`, and `TESTING` are live.
      - `commitHash` (nullable): Full SHA of the commit that triggered the build.
      - `commitMessage` (nullable)
      - `branch` (nullable): Git branch the commit was pushed to.
      - `commitDate` (format: date-time; nullable): When the triggering commit was authored.
      - `imageName` (nullable): Fully qualified image the build produced (or will produce).
      - `startedAt` (format: date-time; nullable): When the build started. Null while the build is still pending.
      - `completedAt` (format: date-time; nullable): When the build reached a terminal state. Null while the build is live.
      - `error` (nullable): Failure detail for `FAILED` / `TEST_FAILED` builds; null otherwise.
    - Example `build`: `{"id":"build_abc123","status":"COMPLETED","commitHash":"9f2c1ab4e7d03b5a6c8e1f20d4a9b7c3e5f60812","commitMessage":"bump model","branch":"main","commitDate":"2026-06-01T12:00:00Z","imageName":"registry.runpod.net/repo:abc1234","startedAt":"2026-06-01T12:00:05Z","completedAt":"2026-06-01T12:04:31Z","error":null}`
- `401`: Authentication failed because the bearer token is missing, malformed, expired, or invalid.
  - Media type: `application/problem+json`
    - Schema (object)
      - `title` (required; string): Short human-readable summary
      - `status` (required; integer): HTTP status code
      - `detail` (required; string): Human-readable explanation
      - `errors` (array): Individual request-validation failures.
        - `items` (string)
      - `code` (string): Machine-readable reason for the error. Absent when there is none. Routes that set it declare which values they send; branch on `code`, not on `detail`.
    - Example `missingBearerToken`: `{"title":"Unauthorized","status":401,"detail":"missing bearer token"}`
- `403`: The bearer token is valid, but it does not grant access to the requested resource or action.
  - Header `RateLimit` (string): Live quota state for the caller, per the IETF ratelimit-headers draft.
  - Header `RateLimit-Policy` (string): The quota policy behind `RateLimit`, per the IETF ratelimit-headers draft.
  - Media type: `application/problem+json`
    - Schema (object)
      - `title` (required; string): Short human-readable summary
      - `status` (required; integer): HTTP status code
      - `detail` (required; string): Human-readable explanation
      - `errors` (array): Individual request-validation failures.
        - `items` (string)
      - `code` (string): Machine-readable reason for the error. Absent when there is none. Routes that set it declare which values they send; branch on `code`, not on `detail`.
    - Example `insufficientAccess`: `{"title":"Forbidden","status":403,"detail":"access denied"}`
- `404`: The requested resource was not found or is not accessible to the caller.
  - Header `RateLimit` (string): Live quota state for the caller, per the IETF ratelimit-headers draft.
  - Header `RateLimit-Policy` (string): The quota policy behind `RateLimit`, per the IETF ratelimit-headers draft.
  - Media type: `application/problem+json`
    - Schema (object)
      - `title` (required; string): Short human-readable summary
      - `status` (required; integer): HTTP status code
      - `detail` (required; string): Human-readable explanation
      - `errors` (array): Individual request-validation failures.
        - `items` (string)
      - `code` (string): Machine-readable reason for the error. Absent when there is none. Routes that set it declare which values they send; branch on `code`, not on `detail`.
    - Example `notFound`: `{"title":"Not Found","status":404,"detail":"resource not found"}`
- `429`: The caller exceeded its per-user rate limit. The response identifies the window that was exceeded and how long to wait. The `RateLimit` and `RateLimit-Policy` headers (per the IETF ratelimit-headers draft) also accompany successful responses, so clients can track quota before a 429.
  - Header `Retry-After` (integer): Seconds to wait before retrying, per the exceeded window.
  - Header `RateLimit` (string): Live quota state for the caller, per the IETF ratelimit-headers draft.
  - Header `RateLimit-Policy` (string): The quota policy behind `RateLimit`, per the IETF ratelimit-headers draft.
  - Media type: `application/problem+json`
    - Schema (object)
      - `title` (required; string): Short human-readable summary
      - `status` (required; integer): HTTP status code
      - `detail` (required; string): Human-readable explanation
      - `errors` (array): Individual request-validation failures.
        - `items` (string)
      - `code` (string): Machine-readable reason for the error. Absent when there is none. Routes that set it declare which values they send; branch on `code`, not on `detail`.
    - Example `rateLimited`: `{"title":"Too Many Requests","status":429,"detail":"rate limit exceeded for the minute window"}`
- `default`: Error
  - Header `RateLimit` (string): Live quota state for the caller, per the IETF ratelimit-headers draft.
  - Header `RateLimit-Policy` (string): The quota policy behind `RateLimit`, per the IETF ratelimit-headers draft.
  - Media type: `application/problem+json`
    - Schema (object)
      - `title` (required; string): Short human-readable summary
      - `status` (required; integer): HTTP status code
      - `detail` (required; string): Human-readable explanation
      - `errors` (array): Individual request-validation failures.
        - `items` (string)
      - `code` (string): Machine-readable reason for the error. Absent when there is none. Routes that set it declare which values they send; branch on `code`, not on `detail`.

**Required API key scope:** `serverless:read`
