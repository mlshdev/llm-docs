> Pinned source for Runpod main: [hybrid-cloud/overview.mdx](https://github.com/runpod/docs/blob/81e3600dd3ef709b4205e99e8605d0d3bddea0e4/hybrid-cloud/overview.mdx)
> Canonical documentation: https://docs.runpod.io/hybrid-cloud/overview

# Runpod Hybrid Cloud

Run AI workloads on the GPUs you own and on Runpod cloud from one console. Use your own hardware first, and Runpod cloud can handle overflow.

Runpod Hybrid Cloud lets you bring hardware you already own under the same console, CLI, and APIs your team uses on Runpod. Use your own compute first, and Runpod cloud can handle overflow when you need more capacity.

## Requirements

Runpod Hybrid Cloud is available to organizations only. The Runpod team must enable Hybrid Cloud for your organization before it appears in your console. [Contact us](https://www.runpod.io/hybrid-cloud) to get set up.

## How it works

1. In the console, select **Hybrid cloud** in the left sidebar and click **Add compute**. Give your compute a name and click **Next**.
2. Copy the install command that appears and paste it into an SSH session on your machine. This installs the Runpod host controller, a small program that connects your machine to Runpod over an encrypted connection. Open the required firewall ports, then reboot. For full instructions, see [Set up private compute](https://docs.runpod.io/hybrid-cloud/setup).
3. Runpod runs automated hardware checks in the background. Verification usually takes about 10 minutes, and you don't need to do anything. When verification is complete, your compute's status changes to **Online** and its GPU type appears in the console.
4. Your team deploys Pods exactly as they would for any Runpod machine. In the GPU picker, the **Private compute** tab shows your available hardware. The deploy experience is identical to standard Runpod Pods. See [Deploy Pods on your private compute](https://docs.runpod.io/hybrid-cloud/deploy). The **Hybrid Cloud** page shows how many GPUs on your private compute are in use at any time.

## What you get

**One control plane across owned and cloud compute**

Manage the hardware you own and Runpod cloud as a single estate. No scheduling scripts, access tickets, or per-silo tooling.

**Consistent developer experience**

Your team gets the same Runpod console, CLI, and APIs on the hardware you own. SSH still works.

**Your hardware, your data, your boundary**

You own the hardware and the data on it. Runpod orchestrates it without taking ownership. Everything you onboard is visible only to your organization.

**No lock-in**

The host controller uninstalls cleanly. Your workloads are standard containers.

## Who it's for

Runpod Hybrid Cloud is built for teams that own GPU infrastructure and want to put it to work without replatforming.

- **Research institutions and universities**: Give researchers self-service access to the institution's GPUs, with Runpod cloud absorbing overflow when the queue is full.
- **Enterprise teams**: Unify on-prem clusters, hyperscaler reservations, and Runpod cloud under one control plane with org-scoped governance.
- **AI-native startups**: Focus on your core product instead of building your own abstraction across compute providers. Runpod gives you a provider-agnostic API layer out of the box, so you can run on your own hardware first and burst to Runpod cloud when demand spikes, without changing how your team deploys.

## Security

The host controller connects your machine to Runpod over an encrypted overlay network. Everything you onboard is scoped to your organization and isn't visible to other customers. For network requirements, see [Set up private compute](https://docs.runpod.io/hybrid-cloud/setup#requirements). For security reviews, you get a direct line to Runpod engineers to walk the architecture.

## Get started

Runpod Hybrid Cloud is in alpha and available to select customers, and the Runpod team works with you directly to set up your machines. [Request a demo](https://www.runpod.io/hybrid-cloud) to get started.

## Next steps

- [Set up private compute](https://docs.runpod.io/hybrid-cloud/setup).
- [Deploy Pods on your private compute](https://docs.runpod.io/hybrid-cloud/deploy).
- [Troubleshoot private compute](https://docs.runpod.io/hybrid-cloud/troubleshooting).
