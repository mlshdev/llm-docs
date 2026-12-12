> Pinned source for Runpod main: [api-reference-v2/clusters/create-a-cluster.mdx](https://github.com/runpod/docs/blob/66b793c88dc000ea773192ee64b269cb83e2e16b/api-reference-v2/clusters/create-a-cluster.mdx)
> Canonical documentation: https://docs.runpod.io/api-reference-v2/clusters/create-a-cluster

# Create A Cluster

Create a multi-node Runpod Cluster with a consistent compute shape and container configuration across every member Pod.

`POST /v2/clusters`

**Create a cluster**

Creates a multi-node cluster. `compute` sets the homogeneous
pod shape; the container configuration applies to every pod and can be spread
from a template response.

**Authentication:** `bearerAuth`

**Request body** (required)

- Media type: `application/json`
  - Schema
    - allOf:
      - `variant 1`: Reusable container configuration shared across templates, pods, serverless endpoints, and clusters. Adding a field here automatically propagates to all of them.
        - allOf:
          - `variant 1` (object): Container configuration universal to every containerized resource. ContainerConfig composes it and adds `registry`; resources compose ContainerConfig.
            - `args` (string): The container's command, as a single raw string. This is the field `entrypoint` and `cmd` encode into, exposed in its stored form. Two shapes are accepted. A bare shell string is treated as CMD and split into arguments, which is what the console's "Container start command" field writes. A JSON object of the form `{"entrypoint":[...],"cmd":[...]}` sets either or both explicitly. Responses always return both representations: `args` exactly as stored, plus the deconstructed `entrypoint` and `cmd`. Supplying `args` together with `entrypoint` or `cmd` is allowed only when they describe the same command, so a read-modify-write client can send back everything it received. Send `""` to clear, omit to leave unchanged.
            - `cmd` (array): Container CMD in exec form. When the image defines an ENTRYPOINT, this is the argument list passed to it. Encoded into the `args` field; supplying both is allowed only when they describe the same command. Send `[]` to clear, omit to leave unchanged.
              - `items` (string)
            - `entrypoint` (array): Container ENTRYPOINT in exec form, overriding the image's own. Encoded into `args` field; supplying both is allowed only when they describe the same command. Send `[]` to clear, omit to leave unchanged.
              - `items` (string)
            - `disk` (integer; minimum: `1`): Container disk in GB (ephemeral, wiped on restart). On CPU, bounded by the selected vCPU count times `maxContainerDiskGbPerVcpu` from `GET /v2/catalog/cpus`; a larger value is a 400.
            - `env` (object): Environment variables as key-value pairs
              - `additional properties` (string)
            - `image` (string): Docker image reference
            - `ports` (array): Exposed ports, formatted as port/protocol
              - `items` (string)
          - `variant 2` (object)
            - `registry` (nullable): Container registry credential ID for a private image: one of your credentials from `/v2/registries`. Leave it unset for a private Amazon ECR image. Runpod pulls those with an ECR delegation (`/v2/registries/delegations`) matched to the image's account, region and repository at pull time, so there is no delegation ID to pass here (a delegation ID is not a credential ID). A credential set here is used instead of any delegation.
      - `variant 2` (object): Request body for creating a cluster. `compute` defines the homogeneous pod shape; the container configuration (image, env, ports, registry, …) applies to every pod. Pass `templateId` to provision every member pod from a pod template instead of inline container fields. For a private image, pass `registry` (one of your credentials from `/v2/registries`); it is attached to every member pod, and an ID that does not exist or is not yours is a 400. A `RAY` cluster with neither `templateId` nor `image` runs `runpod/ray-cluster:latest`. A `RAY` cluster running the `runpod/ray-cluster` image always exposes the Ray dashboard (`8266/http`); with no `ports` (or template ports) it exposes `8266/http`, `8888/http` and `8889/http`, plus `22/tcp` when `startSsh` is set.
        - `compute` (required; object): The homogeneous compute shape of a cluster. Every pod in the cluster is identical: `podCount` pods, each with `gpuCountPerPod` GPUs of type `gpuTypeId`. Total GPUs = `podCount` \* `gpuCountPerPod`.
          - `gpuTypeId` (required; string; minimum length: `1`): GPU type for every pod in the cluster, as returned by GET /v2/catalog/gpus.
          - `gpuCountPerPod` (required; integer; minimum: `1`): Number of GPUs on each pod. Bounded above by the GPU type's per-cloud maximum (GpuType.maxCount); values beyond it are rejected.
          - `podCount` (required; integer; minimum: `2`; maximum: `250`): Number of pods (nodes) in the cluster.
        - `name` (required; string; minimum length: `1`)
        - `type` (required; string; enum: `APPLICATION`, `TRAINING`, `SLURM`, `RAY`): Cluster type. TRAINING is the generic distributed-training cluster; SLURM provisions a managed Slurm controller/compute topology; RAY provisions a managed Ray head/worker topology; APPLICATION is a general multi-node application cluster.
        - `templateId` (string; minimum length: `1`): ID of a pod template to provision every member pod from. The template supplies the container settings (image, args, disk, env, ports) and the container registry credential for private images. Mutually exclusive with `image`, `args`, `entrypoint`, `cmd`, `disk`, `env`, and `ports` (rejected with 400). `registry` combines with it: an explicit `registry` overrides the template's credential; omit it (or send `null` or an empty string) to use the template's. `mounts` combines with it too: the volume in `mounts` is attached to every member pod, overriding the template's volume settings. The cluster retains the link: the `template` response field is set. Must be a non-serverless pod template accessible to the caller.
        - `dataCenterIds` (array): Preferred data centers for placement. Omit or pass an empty array to let the scheduler choose. A cluster is always placed within a single data center.
          - Example: `["US-TX-3"]`
          - `items` (string)
        - `mounts`: Storage mounts for a cluster create: `persistent` or one `network` volume, not both. Clusters cannot mount global volumes, so `global` is rejected with 422. A mount `path` must not be empty (rejected with 422): an empty path reads as unset and would mount the volume at the template's path, or `/workspace` without a template.
          - allOf:
            - `variant 1` (object): Shared base type for all resources that mount storage volumes. `persistent` and `network` cannot both be set (rejected with 400). Each resource that uses this type sets its own limit on network volumes.
              - `persistent` (object): Host-local persistent storage. Pinned to the pod's host machine — data does not survive a host failure. Disallowed on CPU pods. Mutually exclusive with NetworkMount. Deprecated: prefer NetworkMount for any data you cannot recreate.
                - `size` (required; integer; minimum: `10`): Host-local persistent storage in GB. Minimum 10 GB.
                - `path` (required; string): Mount path inside the container. May be changed via PATCH.
              - `network` (array)
                - `items` (object): Reference to a NetworkVolume. Custom paths are honored at runtime on both GPU and CPU pods. On a pod, the volume can be mounted, moved, or unmounted after creation (see `UpdatePodMounts`).
                  - `volumeId` (required; string): ID of an existing NetworkVolume in the same data center as the pod.
                  - `path` (required; string): Mount path inside the container. No default — must be specified explicitly.
            - `variant 2` (object)
              - `persistent` (object)
                - `path` (string; minimum length: `1`)
              - `network` (array; maximum items: `1`)
                - `items` (object)
                  - `path` (string; minimum length: `1`)
        - `startJupyter` (boolean; default: `false`): Start Jupyter on every member pod, as on pod create.
        - `startSsh` (boolean; default: `false`): Provision SSH access on every member pod: injects a PUBLIC\_KEY environment variable carrying your account's registered SSH public key. Same semantics as the pod create flag.

**Responses**

- `201`: Created
  - Media type: `application/json`
    - Schema (object): A cluster. Cluster-level fields describe the identity and homogeneous shape; `pods` is a lightweight summary of the members. Fetch the full member pods — with their container config, mounts, and runtime state — from `GET /v2/clusters/{id}/pods`.
      - `costCenter`: Cost center this resource's spend is attributed to. Absent when the resource is not attributed to a cost center, or when the caller lacks permission to view cost centers. Managed through `/v2/cost-centers`.
        - allOf:
          - `variant 1` (object)
            - `id` (required; string)
            - `value` (required; string): Cost center name exactly as stored, so it matches billing breakdowns.
      - `tags` (array): The tags on this resource that are visible to the caller. Keys and values are returned exactly as stored. Tags under the reserved `runpod:` prefix, such as the cost center, are never listed here. Absent when the resource's tags are unavailable to the caller; an empty array means none are visible.
        - `items` (object)
          - `id` (required; string): ID of the tag itself, shared by every resource it is attached to.
          - `key` (required; string)
          - `value` (required; string): May be empty.
      - `id` (required; string)
      - `name` (required; string)
      - `type` (required; string; enum: `APPLICATION`, `TRAINING`, `SLURM`, `RAY`): Cluster type. TRAINING is the generic distributed-training cluster; SLURM provisions a managed Slurm controller/compute topology; RAY provisions a managed Ray head/worker topology; APPLICATION is a general multi-node application cluster.
      - `compute` (required; object): The homogeneous compute shape of a cluster. Every pod in the cluster is identical: `podCount` pods, each with `gpuCountPerPod` GPUs of type `gpuTypeId`. Total GPUs = `podCount` \* `gpuCountPerPod`.
        - `gpuTypeId` (required; string; minimum length: `1`): GPU type for every pod in the cluster, as returned by GET /v2/catalog/gpus.
        - `gpuCountPerPod` (required; integer; minimum: `1`): Number of GPUs on each pod. Bounded above by the GPU type's per-cloud maximum (GpuType.maxCount); values beyond it are rejected.
        - `podCount` (required; integer; minimum: `2`; maximum: `250`): Number of pods (nodes) in the cluster.
      - `template` (string): ID of the template this cluster's pods were created from; omitted when they were not created from one.
      - `dataCenterId` (string): Data center the cluster is placed in (a cluster is always within a single data center). Derived from the member pods; omitted until at least one pod is placed.
      - `pods` (required; object): A lightweight summary of a cluster's member pods. Use `GET /v2/clusters/{id}/pods` to retrieve the full pod objects.
        - `total` (required; integer): Number of member pods currently provisioned for the cluster.
        - `byStatus` (required; object): Member pod counts keyed by pod status (the same values as `Pod.status`, e.g. RUNNING, PROVISIONING). Statuses with no pods are omitted.
          - Example: `{"RUNNING":3,"PROVISIONING":1}`
          - `additional properties` (integer)
      - `network`: The cluster's overlay network; omitted until the network is provisioned.
        - allOf:
          - `variant 1` (object): The cluster's private VXLAN overlay network (shared by all member pods).
            - `cidr` (required; string): The overlay network's CIDR block.
            - `vxlanId` (integer): VXLAN network identifier; omitted until assigned.
            - `vxlanPort` (integer): UDP port carrying the VXLAN traffic; omitted until assigned.
      - `primary`: The primary (master) node; omitted until a primary pod is placed. Its `sshEndpoint` is omitted until that pod is RUNNING with SSH exposed.
        - allOf:
          - `variant 1` (object): The cluster's primary (master) node, through which the cluster is typically driven. Omitted until a primary pod has been placed.
            - `podId` (required; string): ID of the primary member pod.
            - `status` (required; string; enum: `PROVISIONING`, `STARTING`, `RUNNING`, `EXITED`, `ERROR`, `TERMINATED`): Lifecycle status of a pod. - `PROVISIONING` — pod is being allocated - `STARTING` — container is starting - `RUNNING` — container is healthy - `EXITED` — container exited (stopped) - `ERROR` — container is in an unrecoverable error state - `TERMINATED` — pod has been permanently deleted
            - `sshEndpoint` (string): Public SSH endpoint (`host:port`) for the primary node; omitted when the primary is not yet RUNNING or does not expose SSH (22/tcp).
      - `createdAt` (required; string; format: date-time)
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
- `409`: The account is at a usage tier limit on concurrent GPUs or on nodes per Instant Cluster, or its plan includes none of that resource. Free capacity or upgrade the plan.
  - Media type: `application/problem+json`
    - Schema: Problem body for a `409`: the standard error fields, plus `code` when the conflict has a machine-readable reason. `code` is absent for the other reasons a route answers `409`, such as a pod whose status does not allow the action.
      - allOf:
        - `variant 1` (object)
          - `title` (required; string): Short human-readable summary
          - `status` (required; integer): HTTP status code
          - `detail` (required; string): Human-readable explanation
          - `errors` (array): Individual request-validation failures.
            - `items` (string)
          - `code` (string): Machine-readable reason for the error. Absent when there is none. Routes that set it declare which values they send; branch on `code`, not on `detail`.
        - `variant 2` (object)
          - `code` (string; enum: `GPU_CONCURRENCY_EXCEEDED`, `HIGH_PERFORMANCE_GPU_CONCURRENCY_EXCEEDED`, `CPU_CONCURRENCY_EXCEEDED`, `INSTANT_CLUSTER_NODE_LIMIT_EXCEEDED`, `FLASHBOOT_ENDPOINT_LIMIT_EXCEEDED`, `NETWORK_VOLUME_SIZE_EXCEEDED`): Machine-readable reason the request conflicts with the account's current state. Branch on this, not on `detail`, whose wording can change. Retrying unchanged does not help; `detail` says what to change. New values may be added. Treat a `code` you do not recognize as a conflict you cannot resolve automatically.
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
  - Media type: `application/problem+json`
    - Schema (object)
      - `title` (required; string): Short human-readable summary
      - `status` (required; integer): HTTP status code
      - `detail` (required; string): Human-readable explanation
      - `errors` (array): Individual request-validation failures.
        - `items` (string)
      - `code` (string): Machine-readable reason for the error. Absent when there is none. Routes that set it declare which values they send; branch on `code`, not on `detail`.

**Required API key scope:** `clusters:write`
