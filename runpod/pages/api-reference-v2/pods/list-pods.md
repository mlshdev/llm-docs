> Pinned source for Runpod main: [api-reference-v2/pods/list-pods.mdx](https://github.com/runpod/docs/blob/0772c9595262d8bca9b68a3a55c7f7742cccaccf/api-reference-v2/pods/list-pods.mdx)
> Canonical documentation: https://docs.runpod.io/api-reference-v2/pods/list-pods

# List Pods

List Pods owned by the authenticated Runpod user, with an option to include member Pods that belong to Runpod Clusters.

`GET /v2/pods`

**List pods**

Returns pods owned by the authenticated user. Cluster member
pods are excluded by default; set `includeClusterPods=true` to include
them (each carries a non-null `cluster` membership block).

Results are cursor-paginated newest-first; an omitted `limit`
defaults to 1000. The cluster-member exclusion is applied before the
page is cut, so a page holds `limit` pods whenever that many remain.
Follow `pagination.nextCursor` until `hasNextPage` is false.

**Authentication:** `bearerAuth`

**Parameters**

- `includeClusterPods` (query; boolean; default: `false`): Include cluster member pods in the result. Defaults to false.
  - Example: `false`
- `filters` (query): Only return resources matching these filters, as URL-encoded JSON. The filters apply before the page is cut, so send the same value with each `cursor` to keep walking the filtered list.
  - Media type: `application/json`
    - Schema (object): An empty object, or an empty `tags` array, filters nothing.
      - `tags` (array; maximum items: `25`): Conditions on the resource's tags. A resource must match every condition; repeating a key adds a condition rather than widening the first one. At most 25, the most tags one resource can carry.
        - `items` (object)
          - `key` (required; string; minimum length: `1`; maximum length: `191`; pattern: `[^\t-\r  - ]`): Tag key, 1–191 characters as sent, with at least one that is not whitespace. Leading and trailing whitespace is ignored. Keys under the reserved `runpod:` prefix, in any letter case, are rejected.
          - `values` (array; maximum items: `100`): Matches a tag under `key` with any one of these values, compared exactly. Omitted or empty, the condition only requires the key to be present. `""` matches a tag whose value is empty. At most 100.
            - `items` (string; maximum length: `191`)
    - Example: `{"tags":[{"key":"env","values":["dev","prod"]},{"key":"team"}]}`
- `cursor` (query; string; minimum length: `1`): Opaque resume cursor — pass the previous response's `pagination.nextCursor` through verbatim; omit for the first page. A cursor is only valid for the operation and parameters that issued it; a malformed or foreign cursor is rejected with 422.
  - Example: `Y3JlYXRlZEF0PTE3NDg3ODA0MDA`
- `limit` (query; integer; minimum: `1`; maximum: `1000`): Page size, 1–1000. Defaults to 1000 when omitted.
  - Example: `50`

**Responses**

- `200`: OK
  - Header `RateLimit` (string): Live quota state for the caller, per the IETF ratelimit-headers draft.
  - Header `RateLimit-Policy` (string): The quota policy behind `RateLimit`, per the IETF ratelimit-headers draft.
  - Media type: `application/json`
    - Schema
      - allOf:
        - `variant 1` (object): A bare list of pods. `GET /v2/clusters/{id}/pods` returns it as-is (a cluster's members are a small, complete set); `GET /v2/pods` composes it with the pagination block via ListPodsResponse.
          - `pods` (required; array)
            - `items`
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
        - `variant 2` (object): Mixin for cursor-paginated list responses. Compose it with `allOf` next to the resource's bare list schema so that a list shape shared with a non-paginated endpoint (e.g. a cluster's member pods) does not inherit a pagination block it cannot honour.
          - `pagination` (required; object): Cursor-pagination metadata, uniform across list endpoints. Every response carries it: follow `nextCursor` while `hasNextPage` is true to walk the full result set.
            - `nextCursor` (required; nullable): Pass as the `cursor` query parameter to fetch the next page. Null on the last page.
            - `hasNextPage` (required; boolean): Whether more items exist after this page.
    - Example `pods`: `{"pods":[{"id":"7h9k2m4n6p","name":"pytorch-training","image":"runpod/pytorch:1.0.2-cu1281-torch280-ubuntu2404","args":"","disk":50,"ports":["8888/http","22/tcp"],"env":{"MODEL_NAME":"llama-3"},"registry":null,"status":"RUNNING","actions":["stop","restart","terminate"],"mounts":{"persistent":{"size":20,"path":"/workspace"}},"gpu":{"id":"NVIDIA GeForce RTX 4090","count":1,"vcpuCount":16,"memory":64},"cloud":"SECURE","dataCenterId":"US-KS-2","cudaVersion":"12.8","ssh":{"proxy":{"host":"ssh.runpod.io","port":22,"username":"7h9k2m4n6p-64411eb2","command":"ssh 7h9k2m4n6p-64411eb2@ssh.runpod.io"},"direct":null},"template":"9x4m2p7v","cost":0.44,"locked":false,"globalNetworking":{"enabled":false},"runtime":null,"createdAt":"2026-06-01T12:00:00Z","startedAt":"2026-06-01T12:02:00Z","stopAt":null,"restarts":{"policy":"ALWAYS","max":null,"terminateOnExit":false,"count":0,"lastExitCode":null}}],"pagination":{"nextCursor":null,"hasNextPage":false}}`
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
- `413`: The response would exceed the response size cap. Request fewer items and retry; on paginated operations, lower `limit`.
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
    - Example `responseTooLarge`: `{"title":"Request Entity Too Large","status":413,"detail":"Response too large for one request. Request fewer items and retry."}`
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

**Required API key scope:** `pods:read`
