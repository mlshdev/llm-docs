> Pinned source for Runpod main: [api-reference-v2/catalog/list-data-centers.mdx](https://github.com/runpod/docs/blob/f2816d8b9fcad61c2615fd9f1ad08001679da423/api-reference-v2/catalog/list-data-centers.mdx)
> Canonical documentation: https://docs.runpod.io/api-reference-v2/catalog/list-data-centers

# List Data Centers

List Runpod data centers with region, compliance, storage types and prices, networking, and optional GPU or CPU availability details.

`GET /v2/catalog/datacenters`

**List data centers**

Returns available data center locations with region, compliance, supported network volume tiers and their prices, pod disk prices, and global networking support. Use include=GPU\_AVAILABILITY or include=CPU\_AVAILABILITY to add per-resource availability arrays to each data center. The regions, networkVolumeTypes, compliance, and globalNetwork query parameters filter the list before it is returned.

**Authentication:** `bearerAuth`

**Parameters**

- `include` (query; array): Comma-separated optional expansions. Supported value: GPU\_AVAILABILITY, CPU\_AVAILABILITY.
- `regions` (query; array): Comma-separated DataCenterRegion enum values. Values within this filter use OR semantics. Different filter families combine with AND.
- `networkVolumeTypes` (query; array): Comma-separated volume types. Supported values: STANDARD, HIGH\_PERFORMANCE. Values within this filter use AND semantics; volumes=STANDARD,HIGH\_PERFORMANCE requires both storage types. Different filter families combine with AND.
- `compliance` (query; array): Comma-separated Compliance enum values. Values within this filter use AND semantics; compliance=GDPR,SOC\_2\_TYPE\_2 requires both certifications. Different filter families combine with AND.
- `globalNetwork` (query; boolean): Filter by global networking support. true returns only data centers that support global networking; false only those that do not. Different filter families combine with AND.
  - Example: `true`

**Responses**

- `200`: OK
  - Header `RateLimit` (string): Live quota state for the caller, per the IETF ratelimit-headers draft.
  - Header `RateLimit-Policy` (string): The quota policy behind `RateLimit`, per the IETF ratelimit-headers draft.
  - Header `Cache-Control` (string; enum: `private`)
  - Media type: `application/json`
    - Schema (object)
      - `dataCenters` (required; array)
        - `items` (object)
          - `id` (required; string)
          - `name` (required; string)
          - `region` (required; string; enum: `NORTH_AMERICA`, `SOUTH_AMERICA`, `EUROPE`, `ASIA`, `MIDDLE_EAST`, `AFRICA`, `OCEANIA`, `ANTARCTICA`, `UNKNOWN`): Continental region containing the data center.
          - `globalNetwork` (required; boolean): Whether this data center supports global networking (private cross-datacenter pod-to-pod network).
          - `networkVolumeTypes` (required; array): Network volume tiers this DC supports. Empty = none.
            - `items` (string; enum: `STANDARD`, `HIGH_PERFORMANCE`): Data center network volume storage type.
          - `networkVolumePrice` (required; object): Price of a new network volume in this data center, in USD per GB per month, for each type in `networkVolumeTypes`; a type the data center does not offer has no price. It is the rate the caller's account is billed for a volume created now, account-specific rates included. An account billed under a postpaid contract may be charged that contract's rates instead.
            - `standardPerGbMonth` (number; format: double): `STANDARD` network volumes.
            - `highPerformancePerGbMonth` (number; format: double): `HIGH_PERFORMANCE` network volumes.
          - `podDiskPrice` (required; object): Pod disk prices in USD per GB per month, charged on top of the GPU or CPU price and the same in every data center. Container disk is the pod's `disk`; volume disk is its `mounts.persistent`. A pod on a reserved private pool is not charged for disk.
            - `containerDiskPerGbMonth` (required; number; format: double): Container disk while the pod runs. A stopped pod's container disk is not charged.
            - `volumeDiskRunningPerGbMonth` (required; number; format: double): Volume disk while the pod runs.
            - `volumeDiskStoppedPerGbMonth` (required; number; format: double): Volume disk while the pod is stopped.
          - `compliance` (required; array): Compliance certifications held by this data center
            - `items` (string; enum: `GDPR`, `ISO_IEC_27001`, `ISO_14001`, `PCI_DSS`, `HITRUST`, `SOC_1_TYPE_2`, `SOC_2_TYPE_2`, `SOC_3_TYPE_2`, `ITAR`, `FISMA_HIGH`, `HIPAA`, `RENEWABLE`): Compliance certifications.
          - `gpuAvailability` (array): Availability of each GPU this data center offers. Present only when requested with include=GPU\_AVAILABILITY, and omitted entirely when the data center offers no GPUs.
            - `items` (object)
              - `id` (required; string): Catalog resource identifier.
              - `name` (required; string): Human-readable catalog resource name.
              - `availability` (required; string; enum: `NONE`, `LOW`, `MEDIUM`, `HIGH`): Catalog stock availability level.
          - `cpuAvailability` (array): Availability of each CPU flavor this data center offers. Present only when requested with include=CPU\_AVAILABILITY, and omitted entirely when the data center offers no CPU flavors.
            - `items` (object)
              - `id` (required; string): Catalog resource identifier.
              - `name` (required; string): Human-readable catalog resource name.
              - `availability` (required; string; enum: `NONE`, `LOW`, `MEDIUM`, `HIGH`): Catalog stock availability level.
    - Example `dataCenters`: `{"dataCenters":[{"id":"US-KS-2","name":"US Kansas 2","region":"NORTH_AMERICA","globalNetwork":true,"networkVolumeTypes":["STANDARD","HIGH_PERFORMANCE"],"networkVolumePrice":{"standardPerGbMonth":0.09,"highPerformancePerGbMonth":0.14},"podDiskPrice":{"containerDiskPerGbMonth":0.1,"volumeDiskRunningPerGbMonth":0.1,"volumeDiskStoppedPerGbMonth":0.2},"compliance":["SOC_2_TYPE_2","ISO_IEC_27001"],"gpuAvailability":[{"id":"NVIDIA GeForce RTX 4090","name":"RTX 4090","availability":"HIGH"}],"cpuAvailability":[{"id":"cpu3c-2-4","name":"Compute-Optimized","availability":"MEDIUM"}]}]}`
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

**Required API key scope:** `catalog:read`
