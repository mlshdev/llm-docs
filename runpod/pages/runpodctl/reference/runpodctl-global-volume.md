> Pinned source for Runpod main: [runpodctl/reference/runpodctl-global-volume.mdx](https://github.com/runpod/docs/blob/0772c9595262d8bca9b68a3a55c7f7742cccaccf/runpodctl/reference/runpodctl-global-volume.mdx)
> Canonical documentation: https://docs.runpod.io/runpodctl/reference/runpodctl-global-volume

# global-volume

Use runpodctl to create, list, inspect, rename, and delete global volumes, the region-independent storage that Pods and Serverless endpoints mount.

Create and manage [global volumes](https://docs.runpod.io/storage/globalvolume/overview) from the command line. A global volume isn't tied to a data center. You create it once and attach it to Pods or Serverless endpoints in any region. The global volume commands need `runpodctl` v3.2.0 or later.

```bash Command
runpodctl global-volume <subcommand> [flags]
```

## Alias

You can use `gv` as a shorthand for `global-volume`:

```bash
runpodctl gv list
```

## Subcommands

### List global volumes

List all the global volumes in your account:

```bash
runpodctl global-volume list
```

### Get global volume details

Get the details of a specific global volume:

```bash
runpodctl global-volume get VOLUME_ID
```

Each command that returns a volume prints it as the [REST API](https://docs.runpod.io/api-reference-v2/global-volumes/get-a-global-volume) returns it, in JSON by default:

```json
{
  "id": "gsb_abc",
  "name": "models",
  "createdAt": "2026-12-08T10:15:00Z",
  "createdByUserId": "user_123"
}
```

`createdByUserId` is `null` when the API doesn't know who created the volume.

### Create a global volume

Create a new global volume:

```bash
runpodctl global-volume create --name "models"
```

A global volume has no size or data center to set: storage grows with the data you add. The command prints the new volume, including the `id` that the other commands take. On a team account, only members with the [Admin role](https://docs.runpod.io/teams/roles-and-permissions) can create a global volume.

#### Create flags

**--name (type: string; required)**

Volume name, from 1 to 191 characters. Names don't have to be unique.

### Rename a global volume

Change the name of a global volume:

```bash
runpodctl global-volume update VOLUME_ID --name "models-v2"
```

#### Update flags

**--name (type: string; required)**

New volume name, from 1 to 191 characters.

### Delete a global volume

Delete a global volume:

```bash
runpodctl global-volume delete VOLUME_ID
```

The command fails while the volume is mounted. Before you delete it, terminate every Pod that mounts it, including stopped Pods, and detach it from every Serverless endpoint.

> **Warning**
>
> Deleting a global volume permanently removes all data stored on it. Back up any data you need before you delete the volume.

## Related commands

- [`runpodctl network-volume`](https://docs.runpod.io/runpodctl/reference/runpodctl-network-volume)
- [`runpodctl pod create`](https://docs.runpod.io/runpodctl/reference/runpodctl-pod)
