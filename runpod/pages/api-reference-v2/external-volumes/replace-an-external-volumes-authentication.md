> Pinned source for Runpod main: [api-reference-v2/external-volumes/replace-an-external-volumes-authentication.mdx](https://github.com/runpod/docs/blob/26c3cd1cfa140abf25be88c24be9eac964d78558/api-reference-v2/external-volumes/replace-an-external-volumes-authentication.mdx)
> Canonical documentation: https://docs.runpod.io/api-reference-v2/external-volumes/replace-an-external-volumes-authentication

# Replace An External Volumes Authentication

Replace the authentication Runpod uses to reach an external volume's storage through the REST API, checked against the storage before it is saved.

`PUT /v2/external-volumes/{id}/authentication`

**Replace an external volume's authentication**

Replaces the volume's whole `authentication`, including its `type`.
The new authentication is checked against the storage first; on
failure the stored authentication is unchanged and the request fails
with `400`. Pods and serverless workers started afterwards use the new
authentication; running ones keep the old one until they restart.

**Authentication:** `bearerAuth`

**Parameters**

- `id` (path; required; string): External volume identifier
  - Example: `ext_abc`

**Request body** (required)

- Media type: `application/json`
  - Schema: The volume's new authentication, under the volume's `protocol` — a discriminated union on `protocol`.
    - oneOf:
      - `variant 1` (object)
        - `protocol` (required; string; enum: `S3`): The volume's protocol. Always `S3` for this variant.
        - `authentication` (required): How Runpod authenticates to the bucket — a discriminated union on `type`.
          - oneOf:
            - `variant 1` (object): An access key pair scoped to the bucket. Runpod checks that it can list and read under the prefix before saving it.
              - `type` (required; string; enum: `ACCESS_KEY`): Authentication discriminator. Always `ACCESS_KEY` for this variant.
              - `accessKeyId` (required; string; pattern: `^[^\x00-\x1f\x7f"'\\]+$`)
              - `secretAccessKey` (required; string; pattern: `^[^\x00-\x1f\x7f"'\\]+$`): Write-only; never returned.
  - Example `accessKey`: `{"protocol":"S3","authentication":{"type":"ACCESS_KEY","accessKeyId":"AKIAIOSFODNN7EXAMPLE","secretAccessKey":"wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"}}`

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
- `400`: The request could not be processed because it is malformed or conflicts with request rules.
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
    - Example `badRequest`: `{"title":"Bad Request","status":400,"detail":"request could not be processed"}`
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
- `413`: The incoming request body exceeds 1048576 bytes (1 MiB). Body size is checked after authentication and rate limiting. GET and DELETE reject any nonempty request body with `422` instead. An operation can also return this status when the request it expands into is too large, even if the incoming body is within the limit.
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
    - Example `requestTooLarge`: `{"title":"Request Entity Too Large","status":413,"detail":"Request body exceeds the 1048576 byte limit."}`
- `422`: The request body or parameters were syntactically valid but failed validation.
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
    - Example `validationFailed`: `{"title":"Unprocessable Entity","status":422,"detail":"Request validation failed."}`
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

**Required API key scope:** `secrets:write`
