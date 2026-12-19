> Pinned source for Runpod main: [api-reference-v2/pods/create-a-pod.mdx](https://github.com/runpod/docs/blob/f2816d8b9fcad61c2615fd9f1ad08001679da423/api-reference-v2/pods/create-a-pod.mdx)
> Canonical documentation: https://docs.runpod.io/api-reference-v2/pods/create-a-pod

# Create A Pod

Create a Runpod Pod with GPU or CPU compute, container or template settings, storage, networking, and deployment constraints.

`POST /v2/pods`

**Create a pod**

Creates a new pod. `name` is always required; supply exactly one of
`gpu` or `cpu` to select compute (a GPU or a CPU pod). Container
settings come from the body, from a template referenced by
`templateId` (body fields override the template's), or both; `image`
is required unless `templateId` is set. See `CreatePodRequest` for
the full body.

Returns `201` with the created pod. Provisioning is asynchronous: the
pod starts in `PROVISIONING`, transitions through `STARTING`, and
reaches `RUNNING` once its container is healthy. Poll `getPod` (or
watch the pod's `status`) to observe readiness rather than assuming
the pod is running when this call returns.

An `Idempotency-Key` cannot be combined with `queue` (`400`): a create
that ends queued does not use the key, so a retry could queue twice.

## Checking what you can deploy

This endpoint places one specific GPU type. It does not search for
capacity, and it does not fall back to a different GPU. To find out
what is deployable before you call it, read the catalog:

- [List GPU types](https://docs.runpod.io/api-reference-v2/catalog/list-gpu-types)
  — GPU types with pricing, per-cloud ceilings, and, with
  `include=AVAILABILITY&product=POD`, current pod stock.
- [List data centers](https://docs.runpod.io/api-reference-v2/catalog/list-data-centers)
  — locations, with `include=GPU_AVAILABILITY` for stock per data
  center.

Both accept filters that combine, so you can narrow by location and by
compute in one request — for example
`GET /v2/catalog/datacenters?regions=EUROPE&include=GPU_AVAILABILITY`
returns only European data centers, each carrying the GPU types
currently available there.

## Deploying under region and GPU constraints

If you need a particular GPU in a particular geography, the working
pattern is read-then-create: narrow the catalog to an acceptable
(data center, GPU) set, then call this endpoint once per candidate in
your order of preference until one returns `201`. The runnable sample
alongside this operation does exactly that.

Availability can change between the catalog read and the create call,
so treat the catalog as a way to order your candidates, not as a
reservation — a create can still fail for capacity on a GPU the
catalog just reported as available.

Which failures are worth retrying:

| Status | Meaning                                                                                                                                            | Do                                         |
| ------ | -------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ |
| `422`  | The body does not match the contract. `errors` lists each violation.                                                                               | Fix the request. Never retry.              |
| `400`  | The body matches the contract but was rejected — either it breaks a cross-field rule, or this GPU and data center combination could not be placed. | Try your next candidate.                   |
| `402`  | Insufficient balance.                                                                                                                              | Stop; no candidate will succeed.           |
| `403`  | Your account cannot access the requested pool.                                                                                                     | Skip this candidate, keep going.           |
| `429`  | Rate limited.                                                                                                                                      | Back off using `Retry-After`, then resume. |
| `5xx`  | Transient server failure.                                                                                                                          | Retry the same candidate with backoff.     |

Requests larger than 102400 bytes receive `413` after authentication
and rate limiting, before deployment processing. Reduce the serialized
JSON request body and retry.

This limit also applies to the deployment request built from your input
and any referenced template. A small request can therefore receive `413`
if inherited template settings make the combined request too large.
Reduce environment variables or command values in your request or template
and retry.

`400` covers both "your request breaks a rule" and "no capacity",
because capacity exhaustion currently carries no machine-readable code
of its own — only a human-readable `detail`. A rule violation is
deterministic, so it fails identically on every candidate: if *every*
candidate returns `400`, read the last `detail` as a problem with the
request rather than as absent capacity.

**Authentication:** `bearerAuth`

**Parameters**

- `Idempotency-Key` (header; string; minimum length: `1`; maximum length: `128`): Makes the create safe to retry after a lost response. Repeating the request with the same key and the same body within 24 hours returns what the first request created instead of creating another: the same `201`, with the resource in its current state. The same key with a different body is a `409`. If what the first request created has been deleted since, the retry is a `409` too: use a new key. A create that fails before anything is created does not use the key, so a retry with it creates again. After 24 hours the key expires and the same request creates anew. Keys are unique per caller, separately for pods and for endpoints, and are compared without regard to case: a key that differs from an earlier one only in case is a `409`. Leading and trailing whitespace is not part of the key (HTTP strips it from header values).
  - Example: `create-7f3c9a`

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
      - `variant 2`
      - `variant 3`
      - `variant 4` (object): Request body for creating a pod. Exactly one of `gpu` or `cpu` must be set — enforced at the handler layer. For CPU pods, memory is derived by the API from the selected flavor's RAM multiplier; clients provide only CPU flavor and vCPU count. CPU pods support container disk, network volumes, and a global volume; `mounts.persistent` is invalid when `cpu` is set. `image` is required unless `templateId` is set.
        - `name` (required; string; minimum length: `1`)
        - `cloud` (default: `SECURE`): Cloud tier. Defaults to `SECURE` when omitted.
          - allOf:
            - `variant 1` (string; enum: `SECURE`, `COMMUNITY`): Cloud tier. - `SECURE` — Runpod-owned datacenter hardware - `COMMUNITY` — community-hosted hardware
        - `cpu`
          - allOf:
            - `variant 1` (object)
              - `id` (required; string; minimum length: `1`): CPU flavor identifier, as returned by GET /v2/catalog/cpus.
              - `vcpuCount` (required; integer; minimum: `2`): Number of vCPUs. Must be valid for the selected CPU flavor and must be a power of two.
        - `dataCenterIds` (array): Preferred data centers for placement. Omit or pass an empty array to let the scheduler choose.
          - `items` (string)
        - `globalNetworking` (boolean; default: `false`): Enable global networking, giving the pod a private IP reachable across data centers. Requires an NVIDIA GPU and a global-networking-enabled data center. See `GET /v2/catalog/datacenters` (`globalNetwork`) for eligible data centers.
        - `gpu`: GPU request for a pod create. Carries the CUDA host constraints, which live here rather than at the body's top level so they are unrepresentable on a CPU pod.
          - allOf:
            - `variant 1` (object)
              - `id` (required; string): GPU type identifier
              - `count` (integer; default: `1`; minimum: `1`; maximum: `1024`): Number of GPUs
            - `variant 2` (object)
              - `allowedCudaVersions` (array): Acceptable CUDA versions for the host machine, as `major.minor`. Omit to accept any version. Matching is exact, so a version no machine reports yields a capacity error rather than a fallback — discover valid values per GPU type via `GET /v2/catalog/gpus?include=AVAILABILITY&product=POD` (`cudaVersions`). A non-empty set is mutually exclusive with minCudaVersion (400 if both are sent). An explicit `[]` states no constraint, so it may accompany a floor.
                - `items` (string; pattern: `^\d+\.\d+$`)
              - `minCudaVersion` (string; pattern: `^\d+\.\d+$`): Lowest acceptable CUDA version for the host machine, as `major.minor`, compared numerically rather than as a decimal — so 12.11 is above 12.2. Use this for an open-ended floor and allowedCudaVersions for an exact set. Mutually exclusive with a non-empty allowedCudaVersions (400 if both are sent); an explicit `[]` there states no constraint and may accompany this floor.
              - `minRamPerGpu` (integer; minimum: `1`; maximum: `65536`): Minimum host system RAM in GB per requested GPU. This is a placement filter, not a resource request. The actual total allocated system RAM may be higher and is returned in gpu.memory.
              - `minVcpuCountPerGpu` (integer; minimum: `1`; maximum: `4096`): Minimum host vCPU count per requested GPU. This is a placement filter, not a resource request. The actual total allocated vCPU count may be higher and is returned in gpu.vcpuCount.
        - `mounts`: Storage mounts attached to a pod. `persistent` (the volume disk) is mutually exclusive with both `network` and `global` (enforced at the handler with 400 if combined). A pod takes up to 4 network volumes and 1 global volume. Every network volume must be in the pod's data center, each volume may be listed once, and mount paths must not overlap; a request that breaks one of these is rejected. To change a pod's mounts after creation, see `UpdatePodMounts`.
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
              - `network` (array; maximum items: `4`): Up to 4 network volumes, all in the pod's data center.
                - `items` (object): Reference to a NetworkVolume. Custom paths are honored at runtime on both GPU and CPU pods. On a pod, the volume can be mounted, moved, or unmounted after creation (see `UpdatePodMounts`).
                  - `volumeId` (required; string): ID of an existing NetworkVolume in the same data center as the pod.
                  - `path` (required; string): Mount path inside the container. No default — must be specified explicitly.
              - `global` (array; maximum items: `1`): At most one global volume, with no data center constraint. Combinable with `network` but not with `persistent` (rejected with 400): a persistent disk is dropped whenever a volume is attached. Same PATCH rules as `network`.
                - `items` (object): Reference to a GlobalVolume. Usage-billed, so it has no size. On a pod, the volume can be mounted, moved, or unmounted after creation (see `UpdatePodMounts`).
                  - `volumeId` (required; string): ID of an existing GlobalVolume.
                  - `path` (string): Mount path inside the container. Optional; a default is chosen for you when omitted.
              - `external` (array; maximum items: `1`): At most one external volume, with no data center constraint. A pod mounts at most one global or external volume, so `external` cannot be combined with `global`; it is combinable with `network` but not with `persistent` (both rejected with 400). Same PATCH rules as `global`.
                - `items` (object): Reference to an ExternalVolume. On a pod, the volume can be mounted, moved, or unmounted after creation (see `UpdatePodMounts`).
                  - `volumeId` (required; string): ID of an existing ExternalVolume.
                  - `path` (string): Mount path inside the container. Optional; a default is chosen for you when omitted.
        - `startJupyter` (boolean; default: `false`): Create-time flag telling the provisioner to start JupyterLab: injects a generated `JUPYTER_PASSWORD` environment variable, unless the request already sets one. Only images that honor the convention start Jupyter from it (Runpod official images do); expose `8888/http` in `ports` to reach it. Not part of the pod's readable config — never returned by GET and not changeable by PATCH.
        - `startSsh` (boolean; default: `false`): Create-time flag telling the provisioner to set up SSH access: injects a `PUBLIC_KEY` environment variable carrying your account's registered SSH public keys, unless the request already sets one. **Requires registered keys** (`PUT /v2/account/ssh-keys`); with none registered the flag does nothing and the pod has no SSH access. Only images that honor the convention start sshd from it (all Runpod official images do). Connect using the pod's `ssh` block; the `ssh.direct` variant additionally needs a `22/tcp` entry in `ports`. Not part of the pod's readable config — never returned by GET and not changeable by PATCH.
        - `templateId` (string; minimum length: `1`): ID of a pod template to base this pod on. The template is resolved at create time into the same container settings you could otherwise spread into this body (image, args, disk, ports, env, registry, persistent mount, startSsh, startJupyter, allowedCudaVersions); explicit body fields override the template's, except `env`, which is merged per key with body values winning. Sending either CUDA field (`gpu.allowedCudaVersions` or `gpu.minCudaVersion`) replaces the template's CUDA constraint entirely, and CPU pods ignore it (like the persistent mount). The template is a one-time source of settings: later template edits do not affect the pod, and the created pod does not retain a link to the template (`template` stays null). The template may be one of your own or a public catalog template — see `GET /v2/catalog/templates` (unknown or inaccessible ID → 404) — and must not be a serverless template (→ 422). CPU pods do not inherit a template's persistent mount.
        - `queue` (object): Queue the pod for deploy-when-available instead of failing when the requested GPU has no capacity. The create call still tries to deploy first; only a capacity failure queues the request, and any other failure is returned as it would be without `queue`. A queued pod is placed by a scheduler that retries about every five minutes, in plan priority order, during `allowedHours`, until `expiresAt`. An empty object queues with the defaults. GPU pods on the secure cloud only: `queue` with `cpu` or `globalNetworking` is rejected with `400`. A plan without deploy-when-available is refused with `403`, and one whose queue is full with `409`. A request that matches a pod still queued (same GPU type and count, same settings) returns that queued pod rather than a second one.
          - `startsAt` (string; format: date-time): Begin waiting at this future time instead of now. The create call then does not try to deploy first; the pod is queued at once. A time already past is a `400`.
          - `expiresAt` (string; format: date-time): Stop waiting at this time; the queued pod then reports `EXPIRED`. Defaults to, and is capped at, 30 days after `startsAt` (or after the request when `startsAt` is omitted). A time already past, or one not after `startsAt`, is a `400`.
          - `allowedHours` (object): Hours of the day, in UTC, during which the queued pod may deploy, per weekday. Omit the object to allow any time. A weekday that is omitted is unrestricted; an empty array blocks that whole day. Each entry is an hour from 0 to 23 and allows deploys from that hour to the next.
            - `monday` (array)
              - `items` (integer; minimum: `0`; maximum: `23`)
            - `tuesday` (array)
              - `items` (integer; minimum: `0`; maximum: `23`)
            - `wednesday` (array)
              - `items` (integer; minimum: `0`; maximum: `23`)
            - `thursday` (array)
              - `items` (integer; minimum: `0`; maximum: `23`)
            - `friday` (array)
              - `items` (integer; minimum: `0`; maximum: `23`)
            - `saturday` (array)
              - `items` (integer; minimum: `0`; maximum: `23`)
            - `sunday` (array)
              - `items` (integer; minimum: `0`; maximum: `23`)
          - `notifyEmail` (string; format: email): Also email this address when the pod deploys, or when the queued pod fails or expires. Must be an address on your account (`422` otherwise).
        - `stopAt` (string; format: date-time): RFC 3339 timestamp with a timezone offset, in the future. The pod will be automatically stopped at this time if set.
        - `restarts` (object)
          - `policy` (default: `ALWAYS`)
            - allOf:
              - `variant 1` (string; enum: `ALWAYS`, `ON_FAILURE`, `NEVER`): What happens when the container's main process exits. - `ALWAYS` — restart after any exit, up to `restarts.max` times (default). - `ON_FAILURE` — restart only after a non-zero exit, up to `restarts.max` times. - `NEVER` — never restart. When the container exits and won't be restarted, the pod is stopped, or terminated if `restarts.terminateOnExit` is true. On most templates PID 1 is a start script, so your own script finishing doesn't exit the container, and exec'd commands never do.
          - `max` (integer; minimum: `1`; maximum: `2147483647`): Not allowed with `policy: NEVER`. Omit for no cap.
          - `terminateOnExit` (boolean; default: `false`)
  - Example `gpuPod`: `{"name":"pytorch-training","image":"runpod/pytorch:1.0.2-cu1281-torch280-ubuntu2404","gpu":{"id":"NVIDIA GeForce RTX 4090","count":1,"minRamPerGpu":32,"minVcpuCountPerGpu":8},"disk":50}`
  - Example `gpuPodWithLifecycle`: `{"name":"pytorch-training","image":"runpod/pytorch:1.0.2-cu1281-torch280-ubuntu2404","gpu":{"id":"NVIDIA GeForce RTX 4090","count":1},"disk":50,"stopAt":"2026-11-16T21:00:00Z","restarts":{"policy":"ON_FAILURE","max":3}}`

**Responses**

- `201`: Created
  - Header `RateLimit` (string): Live quota state for the caller, per the IETF ratelimit-headers draft.
  - Header `RateLimit-Policy` (string): The quota policy behind `RateLimit`, per the IETF ratelimit-headers draft.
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
        - `variant 2` (object)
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
          - `status` (required; string; enum: `PROVISIONING`, `STARTING`, `RUNNING`, `EXITED`, `ERROR`, `TERMINATED`): Lifecycle status of a pod. - `PROVISIONING` — pod is being allocated - `STARTING` — container is starting - `RUNNING` — container is healthy - `EXITED` — container exited (stopped) - `ERROR` — container is in an unrecoverable error state - `TERMINATED` — pod has been permanently deleted
          - `actions` (required; array): Valid state transitions for the current status.
            - `items` (string; enum: `start`, `stop`, `restart`, `terminate`): State transition to trigger on a pod.
          - `mounts` (required): Storage mounts attached to a pod. `persistent` (the volume disk) is mutually exclusive with both `network` and `global` (enforced at the handler with 400 if combined). A pod takes up to 4 network volumes and 1 global volume. Every network volume must be in the pod's data center, each volume may be listed once, and mount paths must not overlap; a request that breaks one of these is rejected. To change a pod's mounts after creation, see `UpdatePodMounts`.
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
                - `network` (array; maximum items: `4`): Up to 4 network volumes, all in the pod's data center.
                  - `items` (object): Reference to a NetworkVolume. Custom paths are honored at runtime on both GPU and CPU pods. On a pod, the volume can be mounted, moved, or unmounted after creation (see `UpdatePodMounts`).
                    - `volumeId` (required; string): ID of an existing NetworkVolume in the same data center as the pod.
                    - `path` (required; string): Mount path inside the container. No default — must be specified explicitly.
                - `global` (array; maximum items: `1`): At most one global volume, with no data center constraint. Combinable with `network` but not with `persistent` (rejected with 400): a persistent disk is dropped whenever a volume is attached. Same PATCH rules as `network`.
                  - `items` (object): Reference to a GlobalVolume. Usage-billed, so it has no size. On a pod, the volume can be mounted, moved, or unmounted after creation (see `UpdatePodMounts`).
                    - `volumeId` (required; string): ID of an existing GlobalVolume.
                    - `path` (string): Mount path inside the container. Optional; a default is chosen for you when omitted.
                - `external` (array; maximum items: `1`): At most one external volume, with no data center constraint. A pod mounts at most one global or external volume, so `external` cannot be combined with `global`; it is combinable with `network` but not with `persistent` (both rejected with 400). Same PATCH rules as `global`.
                  - `items` (object): Reference to an ExternalVolume. On a pod, the volume can be mounted, moved, or unmounted after creation (see `UpdatePodMounts`).
                    - `volumeId` (required; string): ID of an existing ExternalVolume.
                    - `path` (string): Mount path inside the container. Optional; a default is chosen for you when omitted.
          - `gpu`: Present for GPU pods; omitted from CPU pods.
            - allOf:
              - `variant 1`
                - allOf:
                  - `variant 1` (object)
                    - `id` (required; string): GPU type identifier
                    - `count` (integer; default: `1`; minimum: `1`; maximum: `1024`): Number of GPUs
                  - `variant 2` (object)
                    - `vcpuCount` (required; number; format: double; minimum: `1`): Total vCPU count allocated to the pod across all requested GPUs.
                    - `memory` (required; number; format: double; minimum: `1`): Total system RAM in GB allocated to the pod across all requested GPUs.
          - `cpu`: Present for CPU pods; omitted from GPU pods.
            - allOf:
              - `variant 1`
                - allOf:
                  - `variant 1` (object)
                    - `id` (required; string; minimum length: `1`): CPU flavor identifier, as returned by GET /v2/catalog/cpus.
                    - `vcpuCount` (required; integer; minimum: `2`): Number of vCPUs. Must be valid for the selected CPU flavor and must be a power of two.
                  - `variant 2` (object)
                    - `memory` (required; integer; minimum: `1`): Memory allocated to the pod in GB.
          - `cloud` (required; string; enum: `SECURE`, `COMMUNITY`): Cloud tier. - `SECURE` — Runpod-owned datacenter hardware - `COMMUNITY` — community-hosted hardware
          - `dataCenterId` (required; nullable): Data center where the pod is running (assigned by scheduler)
          - `cudaVersion` (required; nullable): CUDA version reported by the host machine. Retained while the pod is stopped — a stopped pod keeps its machine assignment and resumes onto the same host. Null means unknown or not applicable (CPU pods, or a host that has not reported one), not that CUDA is absent.
          - `ssh` (required): SSH connection details, via the Runpod proxy or directly to the pod's published `22/tcp` port.
            - allOf:
              - `variant 1` (object): How to connect to this pod over SSH. Both variants authenticate with the account's registered SSH public keys (`PUT /v2/account/ssh-keys`), which reach the pod only if it was created with `startSsh` — a pod created without it has no SSH access regardless of what this block reports.
                - `proxy` (required): Connection through Runpod's SSH proxy. Works without exposing a port and without a public IP, but carries an interactive shell only — SCP, SFTP, rsync, and port forwarding need `direct`. Null until the pod has a machine assignment.
                  - anyOf:
                    - `variant 1` (object): One way to reach the pod over SSH, as both its parts and a ready-to-run invocation.
                      - `host` (required; string): Hostname or IP to connect to.
                      - `port` (required; integer): TCP port to connect to.
                      - `username` (required; string): SSH username. For the proxy this is an opaque routing token, not a user account on the pod.
                      - `command` (required; string): The equivalent `ssh` invocation, ready to run. Add `-i <path>` if the matching private key is not one of your default identities, and `-o StrictHostKeyChecking=no` to skip the host-key prompt on short-lived pods.
                    - `variant 2` (null)
                - `direct` (required): Connection straight to the pod's sshd over its published `22/tcp` mapping. Supports the full SSH feature set. Null unless `22/tcp` is in `ports` and the running pod has been assigned a public port for it — so it is usually absent while the pod is provisioning or stopped. It can still appear on a stopped pod, so check that `status` is `RUNNING` before connecting. Also null when listing pods with `GET /v2/pods`; fetch a single pod by ID to obtain the live mapping.
                  - anyOf:
                    - `variant 1` (object): One way to reach the pod over SSH, as both its parts and a ready-to-run invocation.
                      - `host` (required; string): Hostname or IP to connect to.
                      - `port` (required; integer): TCP port to connect to.
                      - `username` (required; string): SSH username. For the proxy this is an opaque routing token, not a user account on the pod.
                      - `command` (required; string): The equivalent `ssh` invocation, ready to run. Add `-i <path>` if the matching private key is not one of your default identities, and `-o StrictHostKeyChecking=no` to skip the host-key prompt on short-lived pods.
                    - `variant 2` (null)
          - `cluster`: Cluster membership; omitted from a standalone pod. Member pods are managed through `/v2/clusters/{id}` — they are excluded from `GET /v2/pods` by default (pass `includeClusterPods=true` to include them) and cannot be modified or deleted via the pod endpoints.
            - allOf:
              - `variant 1` (object): A pod's membership in a cluster.
                - `id` (required; string): ID of the cluster this pod belongs to.
                - `rank` (required; nullable): The pod's node rank within the cluster (NODE\_RANK), or null until the index is assigned during provisioning. Rank 0 is the cluster's entry node (`Cluster.primary`); for SLURM it is the controller.
                - `role`: SLURM or RAY role; omitted for TRAINING/APPLICATION clusters, which do not assign roles.
                  - allOf:
                    - `variant 1` (string; enum: `SLURM_CONTROLLER`, `SLURM_COMPUTE`, `RAY_HEAD`, `RAY_WORKER`): A cluster member's role. Assigned for SLURM and RAY clusters; omitted for TRAINING/APPLICATION members.
                - `ip` (string): The pod's address on the cluster's private overlay network; omitted until the address is assigned.
          - `template` (required; nullable): ID of the template this pod was created from
          - `cost` (required; number; format: float): The pod's hourly compute rate in USD. It's returned in every status, including `EXITED`, so it isn't what you're paying right now: a stopped pod isn't billed for compute, only for its volume disk.
          - `locked` (required; boolean): Whether the pod is locked (prevents stopping or resetting)
          - `globalNetworking` (required; object)
            - `enabled` (required; boolean): Whether global networking is enabled, giving the pod a private IP reachable across data centers. Derived from whether the pod has an assigned global-network address.
            - `ip` (string): The pod's assigned global-networking IP. Present only when enabled.
            - `internalDns` (string): Internal DNS name (`<podId>.runpod.internal`), reachable from other globally-networked pods in the same account. Present only when enabled.
          - `runtime` (required): Live utilization metrics. Null when the pod is not RUNNING, and when listing pods with `GET /v2/pods`; fetch a single pod by ID to obtain metrics.
            - anyOf:
              - `variant 1` (object): Live utilization metrics for a running pod.
                - `uptime` (integer): Seconds since the container started
                - `gpus` (array)
                  - `items` (object): Per-GPU utilization metrics.
                    - `util` (integer)
                    - `memoryUtil` (integer)
                - `cpu` (object): Single-value utilization percentage (0–100). Shared by `cpu` and `memory`.
                  - `util` (integer)
                - `memory` (object): Single-value utilization percentage (0–100). Shared by `cpu` and `memory`.
                  - `util` (integer)
                - `ports` (array)
                  - `items` (object): Live port mapping for a running pod.
                    - `private` (integer)
                    - `public` (nullable)
                    - `type` (string)
                    - `ip` (nullable)
              - `variant 2` (null)
          - `createdAt` (required; string; format: date-time)
          - `startedAt` (required; format: date-time; nullable)
          - `stopAt` (required; format: date-time; nullable): When the pod will be stopped automatically. Null when no stop is scheduled. Every stop clears it.
          - `restarts` (required; object)
            - `policy` (required; string; enum: `ALWAYS`, `ON_FAILURE`, `NEVER`): What happens when the container's main process exits. - `ALWAYS` — restart after any exit, up to `restarts.max` times (default). - `ON_FAILURE` — restart only after a non-zero exit, up to `restarts.max` times. - `NEVER` — never restart. When the container exits and won't be restarted, the pod is stopped, or terminated if `restarts.terminateOnExit` is true. On most templates PID 1 is a start script, so your own script finishing doesn't exit the container, and exec'd commands never do.
            - `max` (required; nullable; minimum: `1`): Maximum number of times the pod is allowed to restart before being stopped (or terminated if `terminateOnExit` is `true`).
            - `terminateOnExit` (required; boolean): Terminate the pod instead of stopping it when the container exits and won't be restarted. Terminating deletes the pod, its container disk and its volume disk.
            - `count` (required; integer; read-only): Restarts the host has made under the restart policy since the container was last (re)started.
            - `lastExitCode` (required; nullable; read-only): Exit code of the container's most recent exit. Kept across stop and start. Null if the container has never exited.
    - Example `pod`: `{"id":"7h9k2m4n6p","name":"pytorch-training","image":"runpod/pytorch:1.0.2-cu1281-torch280-ubuntu2404","args":"","disk":50,"ports":["8888/http","22/tcp"],"env":{"MODEL_NAME":"llama-3"},"registry":null,"status":"PROVISIONING","actions":["start","terminate"],"mounts":{"persistent":{"size":20,"path":"/workspace"}},"gpu":{"id":"NVIDIA GeForce RTX 4090","count":1,"vcpuCount":16,"memory":64},"cloud":"SECURE","dataCenterId":"US-KS-2","cudaVersion":"12.8","ssh":{"proxy":{"host":"ssh.runpod.io","port":22,"username":"7h9k2m4n6p-64411eb2","command":"ssh 7h9k2m4n6p-64411eb2@ssh.runpod.io"},"direct":null},"template":"9x4m2p7v","cost":0.44,"locked":false,"globalNetworking":{"enabled":false},"runtime":null,"createdAt":"2026-06-01T12:00:00Z","startedAt":null,"stopAt":null,"restarts":{"policy":"ALWAYS","max":null,"terminateOnExit":false,"count":0,"lastExitCode":null}}`
- `202`: Queued. The request carried `queue` and the GPU had no capacity (or `queue.startsAt` is in the future), so no pod exists yet. The body is the queued pod; poll `Location` until its `status` leaves `QUEUED`, or cancel it with `DELETE /v2/queued-pods/{id}`.
  - Header `Location` (string): Where to read the queued pod (`GET /v2/queued-pods/{id}`).
  - Header `RateLimit` (string): Live quota state for the caller, per the IETF ratelimit-headers draft.
  - Header `RateLimit-Policy` (string): The quota policy behind `RateLimit`, per the IETF ratelimit-headers draft.
  - Media type: `application/json`
    - Schema (object): A pod waiting for capacity, or the record of one that waited. It carries what identifies and schedules the request; the full container settings are not echoed back, keep your create request.
      - `id` (required; string)
      - `status` (required; string; enum: `QUEUED`, `DEPLOYED`, `FAILED`, `EXPIRED`, `CANCELLED`): Where a queued pod is in its life. - `QUEUED` — waiting for capacity (from `queue.startsAt` when set) - `DEPLOYED` — capacity came and a pod was created; `podId` names it - `FAILED` — capacity came but the deploy was refused for good; `failureReason` says why - `EXPIRED` — `queue.expiresAt` passed without capacity - `CANCELLED` — cancelled with `DELETE /v2/queued-pods/{id}`
      - `podId` (required; nullable): The pod created once capacity came; null until then. Read it with `GET /v2/pods/{id}`.
      - `failureReason` (required): Set only when `status` is `FAILED`.
        - anyOf:
          - `variant 1` (string; enum: `INSUFFICIENT_BALANCE`, `SPENDING_LIMIT`, `GPU_QUOTA_EXCEEDED`, `GPU_CONCURRENCY_EXCEEDED`, `ORG_RESTRICTED`, `UNKNOWN`): Why a `FAILED` queued pod could not deploy once capacity came. - `INSUFFICIENT_BALANCE` — the account balance was too low - `SPENDING_LIMIT` — the deploy would have passed the spending limit - `GPU_QUOTA_EXCEEDED` — the account's quota for this GPU type was reached - `GPU_CONCURRENCY_EXCEEDED` — the plan's concurrent GPU cap was reached - `ORG_RESTRICTED` — the account joined an organization, which cannot use queued deploys - `UNKNOWN` — anything else; contact support
          - `variant 2` (null)
      - `name` (required; string): The name the pod will carry.
      - `image` (required; nullable): The image the pod will run. Null when it comes from `templateId` at deploy time.
      - `templateId` (required; nullable): The template the scheduler resolves at deploy time. Null for queued pods from this API, which expands `templateId` into `image` when the request is made.
      - `gpu` (required; object)
        - `id` (required; string): GPU type identifier
        - `count` (integer; default: `1`; minimum: `1`; maximum: `1024`): Number of GPUs
      - `cloud` (required; string; enum: `SECURE`, `COMMUNITY`): Cloud tier. - `SECURE` — Runpod-owned datacenter hardware - `COMMUNITY` — community-hosted hardware
      - `dataCenterIds` (required; array): The data centers the deploy is limited to; empty when any will do.
        - `items` (string)
      - `queue` (required; object): The `queue` options as stored, with the defaults applied.
        - `startsAt` (required; format: date-time; nullable): When waiting begins. Null when it began with the request.
        - `expiresAt` (required; string; format: date-time): When waiting ends.
        - `allowedHours` (required): Null when any hour is allowed.
          - anyOf:
            - `variant 1` (object): Hours of the day, in UTC, during which the queued pod may deploy, per weekday. Omit the object to allow any time. A weekday that is omitted is unrestricted; an empty array blocks that whole day. Each entry is an hour from 0 to 23 and allows deploys from that hour to the next.
              - `monday` (array)
                - `items` (integer; minimum: `0`; maximum: `23`)
              - `tuesday` (array)
                - `items` (integer; minimum: `0`; maximum: `23`)
              - `wednesday` (array)
                - `items` (integer; minimum: `0`; maximum: `23`)
              - `thursday` (array)
                - `items` (integer; minimum: `0`; maximum: `23`)
              - `friday` (array)
                - `items` (integer; minimum: `0`; maximum: `23`)
              - `saturday` (array)
                - `items` (integer; minimum: `0`; maximum: `23`)
              - `sunday` (array)
                - `items` (integer; minimum: `0`; maximum: `23`)
            - `variant 2` (null)
        - `notifyEmail` (required; format: email; nullable): Null when no email was asked for.
      - `createdAt` (required; string; format: date-time)
      - `resolvedAt` (required; format: date-time; nullable): When the queued pod deployed, failed or expired. Null while it waits, and after a cancel.
    - Example `queuedPod`: `{"id":"clz1x9k4a0000qw3h8s7d2f1g","status":"QUEUED","podId":null,"failureReason":null,"name":"pytorch-training","image":"runpod/pytorch:1.0.2-cu1281-torch280-ubuntu2404","templateId":null,"gpu":{"id":"NVIDIA GeForce RTX 4090","count":1},"cloud":"SECURE","dataCenterIds":["EU-RO-1"],"queue":{"startsAt":null,"expiresAt":"2026-07-01T12:00:00Z","allowedHours":null,"notifyEmail":null},"createdAt":"2026-06-01T12:00:00Z","resolvedAt":null}`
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
- `409`: The request conflicts with the account's current state: \* The account is at a usage tier limit on concurrent GPUs or vCPUs, or its plan includes none of that resource. Free capacity or upgrade the plan. \* The request carried `queue`, but the account already has as many queued pods as its plan allows. Cancel a queued pod or upgrade the plan.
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
- `413`: The incoming request body, or the request it expands into, exceeds the 102400 byte limit or is rejected as too large.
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

**Required API key scope:** `pods:write`
