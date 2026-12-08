> Pinned source for Runpod main: [hybrid-cloud/deploy.mdx](https://github.com/runpod/docs/blob/6080a679b0568200bbc47c1c8b25e265bf40004e/hybrid-cloud/deploy.mdx)
> Canonical documentation: https://docs.runpod.io/hybrid-cloud/deploy

# Deploy Pods on your private compute

Deploy Pods onto the compute your organization has connected to Runpod, using the same console workflow you use for Runpod cloud.

After your compute reaches **Online**, anyone in your organization can deploy Pods on it. You use the same deploy flow you already use for Runpod cloud. The only difference is where you pick the GPU.

## Requirements

- Private compute with the **Online** status. See [Set up private compute](https://docs.runpod.io/hybrid-cloud/setup).
- Membership in the organization that owns the compute, with permission to deploy Pods. See [Roles](https://docs.runpod.io/organizations/org-roles).

## Deploy a Pod

1. In the Runpod console, make sure your organization is selected, then go to **Pods** and click **Deploy**.
2. In the **Compute** section, select the **Private compute** tab. It lists the GPU types available on your organization's online compute. Select the GPU you want.
3. Configure the rest of the Pod the way you normally would, including the template, storage, and environment variables. Then click **Deploy**. For details on each Pod setting, see [Manage Pods](https://docs.runpod.io/pods/manage-pods).

> **Tip**
>
> You can also start from the **Hybrid Cloud** page: click **Deploy Pod** next to any compute with the **Online** status.

## How placement works

Pods only run on your compute when you select the **Private compute** tab in the GPU picker. Standard deploys always use Runpod compute.

When you deploy on private compute, Runpod places the Pod on your organization's online compute that matches the GPU you selected. Pods deployed on your compute stay within your organization. Other Runpod customers can't deploy to them.

Pods on your private compute don't count against your organization's GPU quota.

## Track usage

The **Hybrid Cloud** page shows how many GPUs on your compute are in use, so you can see available capacity before you deploy.

Each Pod uses whole GPUs. For example, compute with one GPU runs one GPU Pod at a time, and compute with eight GPUs can run up to eight single-GPU Pods.

## Next steps

- [Troubleshoot private compute](https://docs.runpod.io/hybrid-cloud/troubleshooting).
- [Learn more about Pods](https://docs.runpod.io/pods/overview).
