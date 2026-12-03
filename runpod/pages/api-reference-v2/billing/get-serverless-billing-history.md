> Pinned source for Runpod main: [api-reference-v2/billing/get-serverless-billing-history.mdx](https://github.com/runpod/docs/blob/8387a3b08e1e14be6679695aea02c607eee0744c/api-reference-v2/billing/get-serverless-billing-history.mdx)
> Canonical documentation: https://docs.runpod.io/api-reference-v2/billing/get-serverless-billing-history

# Get Serverless Billing History

Retrieve time-bucketed billing history for one or all Runpod Serverless endpoints, including compute, disk, platform, and total costs.

`GET /v2/billing/serverless`

**Get serverless billing history**

Returns serverless endpoint billing detail for the authenticated user, split into time buckets by startTime/endTime with bucketSize or by lastN recent buckets. Use serverlessId to filter to one endpoint; without it, records are emitted per serverless endpoint per bucket; gpuTypeId narrows it to one GPU type. Each record reports endpoint-level GPU, CPU, disk, and total amounts, plus the worker time and disk size billed. This is distinct from pod billing, which covers standalone GPU and CPU pod costs rather than serverless endpoint workloads.

**Authentication:** `bearerAuth`

**Parameters**

- `startTime` (query; string; format: date-time): Start of the billing period (RFC 3339). Defaults to 30 days ago. Snapped down to the start of its bucketSize bucket so the window aligns with the returned records; provide a boundary-aligned value (e.g. midnight for bucketSize=day) to avoid widening.
  - Example: `2026-05-01T00:00:00Z`
- `endTime` (query; string; format: date-time): End of the billing period (RFC 3339), exclusive. Defaults to now. Snapped up to the end of the bucketSize bucket it lands in (unless already on a boundary) so the window aligns with the returned records.
  - Example: `2026-06-01T00:00:00Z`
- `bucketSize` (query; string; enum: `hour`, `day`, `week`, `month`, `year`; default: `day`): Length of each billing time bucket. Defaults to day.
- `lastN` (query; integer; minimum: `1`): Return the last N buckets of bucketSize, ending with the current (in-progress) bucket — e.g. lastN=100 with bucketSize=day is "last 100 days". The resolved window is aligned to bucket boundaries: startTime is the start of the earliest bucket (e.g. midnight of the earliest day) and endTime is the end of the current bucket. Mutually exclusive with startTime/endTime; provide one or the other, not both.
  - Example: `30`
- `serverlessId` (query; string): Filter to a specific serverless endpoint.
  - Example: `jpnw0v75y3qoql`
- `gpuTypeId` (query; string): Filter to spend on one GPU type, as returned by GET /v2/catalog/gpus. CPU pods and CPU serverless workers have no GPU type, so their spend is left out when this is set.
  - Example: `NVIDIA GeForce RTX 4090`

**Responses**

- `200`: OK
  - Header `RateLimit` (string): Live quota state for the caller, per the IETF ratelimit-headers draft.
  - Header `RateLimit-Policy` (string): The quota policy behind `RateLimit`, per the IETF ratelimit-headers draft.
  - Media type: `application/json`
    - Schema (object): Billing records for serverless.
      - `records` (required; array)
        - `items`: A single time-bucketed serverless billing record. Returned by GET /v2/billing/serverless.
          - allOf:
            - `variant 1` (object): Half-open time range \[startTime, endTime) in RFC 3339. On a record it is the time bucket; on a query echo it is the resolved window.
              - `startTime` (required; string; format: date-time): Start of the range, inclusive (RFC 3339).
              - `endTime` (required; string; format: date-time): End of the range, exclusive (RFC 3339).
            - `variant 2` (object): Serverless cost components, inclusive of platform charges. Backs a record's amounts and the metadata totals.
              - `totalAmount` (required; number; format: double): Total serverless cost in USD for the bucket.
              - `gpuAmount` (required; number; format: double): Serverless GPU compute cost in USD for the bucket.
              - `cpuAmount` (required; number; format: double): Serverless CPU compute cost in USD for the bucket.
              - `diskAmount` (required; number; format: double): Serverless disk cost in USD for the bucket.
              - `feeAmount` (required; number; format: double): Unused and always 0. Platform charges are included in the GPU and CPU amounts.
            - `variant 3` (object)
              - `serverlessId` (required; string): The serverless endpoint this record bills. When the serverlessId filter is set every record carries that id; otherwise one record is emitted per serverless endpoint per bucket.
              - `timeBilledMs` (required; integer; format: int64; minimum: `0`): Worker time billed for the endpoint in the bucket, summed across its workers, in milliseconds.
              - `diskSpaceBilledGb` (required; integer; minimum: `0`): Largest worker disk size billed for the endpoint in the bucket, in GB. A size, not usage: it does not grow with the length of the bucket or the number of workers.
      - `metadata` (required; object)
        - `query` (required)
          - allOf:
            - `variant 1`: Resolved query window and granularity (routes without a filter).
              - allOf:
                - `variant 1` (object): Half-open time range \[startTime, endTime) in RFC 3339. On a record it is the time bucket; on a query echo it is the resolved window.
                  - `startTime` (required; string; format: date-time): Start of the range, inclusive (RFC 3339).
                  - `endTime` (required; string; format: date-time): End of the range, exclusive (RFC 3339).
                - `variant 2` (object)
                  - `bucketSize` (required; string; enum: `hour`, `day`, `week`, `month`, `year`; default: `day`): Length of each billing time bucket.
            - `variant 2` (object)
              - `serverlessId` (nullable): The serverlessId filter applied, if any.
              - `gpuTypeId` (nullable): The gpuTypeId filter applied, if any.
        - `recordCount` (required; integer): Number of records returned (buckets times distinct endpoints).
        - `uniqueServerlessCount` (required; integer): Number of distinct serverless endpoints the records span.
        - `totals` (required; object): Serverless cost components, inclusive of platform charges. Backs a record's amounts and the metadata totals.
          - `totalAmount` (required; number; format: double): Total serverless cost in USD for the bucket.
          - `gpuAmount` (required; number; format: double): Serverless GPU compute cost in USD for the bucket.
          - `cpuAmount` (required; number; format: double): Serverless CPU compute cost in USD for the bucket.
          - `diskAmount` (required; number; format: double): Serverless disk cost in USD for the bucket.
          - `feeAmount` (required; number; format: double): Unused and always 0. Platform charges are included in the GPU and CPU amounts.
    - Example `serverlessBilling`: `{"records":[{"startTime":"2026-06-01T00:00:00Z","endTime":"2026-06-02T00:00:00Z","serverlessId":"4m7x2k9q","totalAmount":8.9,"gpuAmount":8.5,"cpuAmount":0,"diskAmount":0.4,"feeAmount":0,"timeBilledMs":3600000,"diskSpaceBilledGb":20}],"metadata":{"query":{"startTime":"2026-06-01T00:00:00Z","endTime":"2026-06-02T00:00:00Z","bucketSize":"day","serverlessId":"4m7x2k9q"},"recordCount":1,"totals":{"totalAmount":8.9,"gpuAmount":8.5,"cpuAmount":0,"diskAmount":0.4,"feeAmount":0},"uniqueServerlessCount":1}}`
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

**Required API key scope:** `billing:read`
