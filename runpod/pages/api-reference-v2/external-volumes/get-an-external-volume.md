> Pinned source for Runpod main: [api-reference-v2/external-volumes/get-an-external-volume.mdx](https://github.com/runpod/docs/blob/0772c9595262d8bca9b68a3a55c7f7742cccaccf/api-reference-v2/external-volumes/get-an-external-volume.mdx)
> Canonical documentation: https://docs.runpod.io/api-reference-v2/external-volumes/get-an-external-volume

# Get An External Volume

Retrieve a Runpod external volume by its ID through the REST API, including its connection and creation details.

`GET /v2/external-volumes/{id}`

**Get an external volume**

Returns a single external volume by ID.

**Authentication:** `bearerAuth`

**Parameters**

- `id` (path; required; string): External volume identifier
  - Example: `ext_abc`

**Responses**

- `200`: OK
  - Header `RateLimit` (string): Live quota state for the caller, per the IETF ratelimit-headers draft.
  - Header `RateLimit-Policy` (string): The quota policy behind `RateLimit`, per the IETF ratelimit-headers draft.
  - Media type: `application/json`
    - Schema (object)
      - `id` (required; string): Unique external volume identifier
      - `name` (required; string): Human-readable name
      - `connection` (required): Where the volume's storage is and how Runpod reaches it — a discriminated union on `protocol`. Clients should ignore volumes whose `protocol` they do not recognize.
        - oneOf:
          - `variant 1` (object)
            - `protocol` (required; string; enum: `S3`): Connection discriminator. Always `S3` for this variant.
            - `bucket` (required; string)
            - `endpointUrl` (required; string): S3 endpoint, such as `https://s3.us-west-004.backblazeb2.com`. `https://s3.amazonaws.com` when the volume was registered without one (Amazon S3).
            - `region` (required; nullable): Bucket region; null when it is detected at mount.
            - `prefix` (required; string): Key prefix mounted as the volume root; empty for the whole bucket.
            - `authentication` (required): How Runpod authenticates to the bucket — a discriminated union on `type`.
              - oneOf:
                - `variant 1` (object): An access key pair. The secret access key is never returned.
                  - `type` (required; string; enum: `ACCESS_KEY`): Authentication discriminator. Always `ACCESS_KEY` for this variant.
                  - `accessKeyId` (required; string)
      - `createdAt` (required; string; format: date-time): When the volume was registered
      - `createdByUserId` (required; nullable): ID of the user who registered the volume, if known
    - Example `externalVolume`: `{"id":"ext_abc","name":"training-data","connection":{"protocol":"S3","bucket":"acme-ml","endpointUrl":"https://s3.amazonaws.com","region":null,"prefix":"datasets","authentication":{"type":"ACCESS_KEY","accessKeyId":"AKIAIOSFODNN7EXAMPLE"}},"createdAt":"2026-10-20T00:00:00Z","createdByUserId":"user_123"}`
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

**Required API key scope:** `volumes:read`
