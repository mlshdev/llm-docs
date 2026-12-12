> Pinned source for Runpod main: [api-reference-v2/pods/update-a-pod.mdx](https://github.com/runpod/docs/blob/66b793c88dc000ea773192ee64b269cb83e2e16b/api-reference-v2/pods/update-a-pod.mdx)
> Canonical documentation: https://docs.runpod.io/api-reference-v2/pods/update-a-pod

# Update A Pod

Update selected settings on an existing Runpod Pod while preserving omitted fields, with guidance on mutable fields and restart behavior.

`PATCH /v2/pods/{id}`

**Update a pod**

Partially updates a pod's configuration. This is a PATCH: only the
fields present in the body are changed, and omitted fields are left
untouched. Use empty values only when you explicitly mean to clear a
field (for example, set `registry` to `null` or set `ports` to `[]`).
See `UpdatePodRequest` for the full body.

Mutable fields: `name`, `image`, `args`, `disk`, `ports`, `env`,
`registry`, `mounts`, `locked`, and `globalNetworking`. Some changes
apply immediately while others (e.g. `globalNetworking`) take effect
on the pod's next start/restart, as noted on the individual fields.

Volumes can be mounted, moved, or unmounted after creation through
`mounts`, one entry per volume; see `UpdatePodMounts` for the rules.

Pods that belong to a Cluster cannot be updated here — manage them
through `/v2/clusters/{id}`.

Returns `200` with the full updated pod.

**Authentication:** `bearerAuth`

**Parameters**

- `id` (path; required; string): Pod identifier
  - Example: `pod_abc123`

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
      - `variant 2` (object)
        - `globalNetworking` (boolean): Enable (true) or disable (false) global networking. Takes effect on the next pod start/restart, not live. Requires an NVIDIA GPU and a global-networking-enabled data center. See `GET /v2/catalog/datacenters` (`globalNetwork`) for eligible data centers.
        - `locked` (boolean): Lock the pod (true) or unlock it (false). Locked pods cannot be stopped or reset.
        - `mounts` (object): Changes to a pod's mounts. Each entry names one volume by `volumeId` and changes only that volume; volumes that are not listed, and kinds that are omitted, are left as they are. Omitting `mounts` or sending `{}` changes nothing. - A listed volume the pod does not have is mounted at `path`. - A listed volume the pod already has moves to `path` (or stays put when `path` is omitted). - `remove: true` unmounts the volume. It cannot be combined with `path`, and the volume must be mounted on the pod. - To swap a volume, remove the old one and add the new one in the same request. Limits are checked against the pod as it would be after the request and rejected with 400: at most 4 network volumes and 1 global volume, and a volume disk cannot share a pod with network or global volumes. A volume disk can be added to a pod that has no volumes mounted (or unmounts them all in the same request), and it can only grow. Removing a volume disk is not supported yet.
          - `persistent` (object): Adds the pod's volume disk, grows it, or moves it. Adding a disk requires `size`; on a pod that already has one, omitted fields are left as they are. Not available on CPU pods.
            - `size` (integer; minimum: `10`): Volume disk size in GB. Can only grow; a smaller size than the current one is rejected with 400.
            - `path` (string; minimum length: `1`): Mount path inside the container.
            - `remove` (boolean): Removes the volume disk. Not supported yet: `remove: true` is rejected with 400.
          - `network` (array; maximum items: `8`): Network volumes to mount, move, or unmount. Up to 8 entries, so a request can unmount 4 volumes and mount 4 others; the pod can still hold at most 4 afterwards.
            - `items` (object): Mounts, moves, or unmounts one network volume. Mounting a volume the pod does not have requires `path`.
              - `volumeId` (required; string): ID of an existing NetworkVolume in the same data center as the pod.
              - `path` (string; minimum length: `1`): Mount path inside the container. Required when mounting; optional when moving a mounted volume.
              - `remove` (boolean): Unmount the volume. Cannot be combined with `path`.
          - `global` (array; maximum items: `2`): Global volumes to mount, move, or unmount. Up to 2 entries, so a request can swap the global volume; the pod can still hold at most 1 afterwards.
            - `items` (object): Mounts, moves, or unmounts the pod's global volume.
              - `volumeId` (required; string): ID of an existing GlobalVolume.
              - `path` (string; minimum length: `1`): Mount path inside the container. Optional; when mounting, a default is chosen for you if omitted.
              - `remove` (boolean): Unmount the volume. Cannot be combined with `path`.
          - `external` (array; maximum items: `2`): External volumes to mount, move, or unmount. Up to 2 entries, so a request can swap the external volume. Afterwards the pod can hold at most one global or external volume.
            - `items` (object): Mounts, moves, or unmounts the pod's external volume.
              - `volumeId` (required; string): ID of an existing ExternalVolume.
              - `path` (string; minimum length: `1`): Mount path inside the container. Optional; when mounting, a default is chosen for you if omitted.
              - `remove` (boolean): Unmount the volume. Cannot be combined with `path`.
        - `name` (string; minimum length: `1`)
        - `templateId` (string): ID of a pod template whose container settings are applied as if they were provided in this PATCH body (image, args, disk, ports, env, registry — mounts are not applied on update). Explicit body fields override the template's; `env` merges template and body per key (body wins) and, per PATCH semantics, replaces the pod's env. One-time application — no link to the template is retained. Must be one of your templates or a public template (unknown or inaccessible ID → 404); must not be a serverless template (→ 422).
        - `stopAt` (format: date-time; nullable): Set, change or clear (`null`) the time the pod is stopped automatically. RFC 3339 with a timezone offset, in the future. Rejected on a stopped pod. `stopAt` and `restarts` never restart the pod. They are applied before the other fields; if the other fields then fail, the error says so and the lifecycle change stays.
        - `restarts`: Fields inside are merged into the pod's current values. `null` resets `policy`, `max` and `terminateOnExit` to their defaults.
          - anyOf:
            - `variant 1` (object): A missing field is left unchanged. `null` resets a field to its default.
              - `policy`: `null` resets to `ALWAYS`. `NEVER` also removes the cap.
                - anyOf:
                  - `variant 1` (string; enum: `ALWAYS`, `ON_FAILURE`, `NEVER`): What happens when the container's main process exits. - `ALWAYS` — restart after any exit, up to `restarts.max` times (default). - `ON_FAILURE` — restart only after a non-zero exit, up to `restarts.max` times. - `NEVER` — never restart. When the container exits and won't be restarted, the pod is stopped, or terminated if `restarts.terminateOnExit` is true. On most templates PID 1 is a start script, so your own script finishing doesn't exit the container, and exec'd commands never do.
                  - `variant 2` (null)
              - `max` (nullable; minimum: `1`; maximum: `2147483647`): `null` removes the cap. Not allowed when the resulting policy is `NEVER`. On its own, it applies to the pod's current policy.
              - `terminateOnExit` (nullable): `null` resets to `false`.
            - `variant 2` (null)
  - Example `renamePod`: `{"name":"renamed-training-pod"}`
  - Example `mountNetworkVolume`: `{"mounts":{"network":[{"volumeId":"vol_abc","path":"/datasets"}]}}`
  - Example `swapNetworkVolume`: `{"mounts":{"network":[{"volumeId":"vol_xyz","remove":true},{"volumeId":"vol_abc","path":"/workspace"}]}}`
  - Example `unmountNetworkVolume`: `{"mounts":{"network":[{"volumeId":"vol_xyz","remove":true}]}}`
  - Example `delayStop`: `{"stopAt":"2026-11-16T22:00:00Z"}`

**Responses**

- `200`: OK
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
    - Example `pod`: `{"id":"7h9k2m4n6p","name":"renamed-training-pod","image":"runpod/pytorch:1.0.2-cu1281-torch280-ubuntu2404","args":"","disk":50,"ports":["8888/http","22/tcp"],"env":{"MODEL_NAME":"llama-3"},"registry":null,"status":"RUNNING","actions":["stop","restart","terminate"],"mounts":{"persistent":{"size":20,"path":"/workspace"}},"gpu":{"id":"NVIDIA GeForce RTX 4090","count":1,"vcpuCount":16,"memory":64},"cloud":"SECURE","dataCenterId":"US-KS-2","cudaVersion":"12.8","ssh":{"proxy":{"host":"ssh.runpod.io","port":22,"username":"7h9k2m4n6p-64411eb2","command":"ssh 7h9k2m4n6p-64411eb2@ssh.runpod.io"},"direct":{"host":"195.26.233.3","port":34446,"username":"root","command":"ssh root@195.26.233.3 -p 34446"}},"template":"9x4m2p7v","cost":0.44,"locked":false,"globalNetworking":{"enabled":false},"runtime":{"uptime":3600,"ports":[{"private":22,"public":34446,"type":"tcp","ip":"195.26.233.3"}]},"createdAt":"2026-06-01T12:00:00Z","startedAt":"2026-06-01T12:02:00Z","stopAt":null,"restarts":{"policy":"ALWAYS","max":null,"terminateOnExit":false,"count":0,"lastExitCode":null}}`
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
- `409`: Pod belongs to a cluster and cannot be modified via the pod endpoints.
  - Media type: `application/problem+json`
    - Schema (object)
      - `title` (required; string): Short human-readable summary
      - `status` (required; integer): HTTP status code
      - `detail` (required; string): Human-readable explanation
      - `errors` (array): Individual request-validation failures.
        - `items` (string)
      - `code` (string): Machine-readable reason for the error. Absent when there is none. Routes that set it declare which values they send; branch on `code`, not on `detail`.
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

**Required API key scope:** `pods:write`
