> Pinned source for Runpod main: [pods/configuration/use-ssh.mdx](https://github.com/runpod/docs/blob/0772c9595262d8bca9b68a3a55c7f7742cccaccf/pods/configuration/use-ssh.mdx)
> Canonical documentation: https://docs.runpod.io/pods/configuration/use-ssh

# Connect to a Pod with SSH

Manage Pods from your local machine using SSH. Review setup, configuration, storage, networking, and operations guidance for Runpod Pods.

SSH provides secure, reliable access to your Pod for long-running processes and full shell capabilities.

## Connection methods

| Method                                                                      | SCP/SFTP support | Setup               | Best for                          |
| --------------------------------------------------------------------------- | ---------------- | ------------------- | --------------------------------- |
| [**Basic SSH**](#basic-ssh-with-key-authentication)                         | No               | SSH key             | Quick access, most Pods           |
| [**Full SSH (public IP)**](#full-ssh-via-public-ip-with-key-authentication) | Yes              | SSH key + public IP | File transfers, full SSH features |
| [**Password-based**](#password-based-ssh)                                   | Yes              | Script + public IP  | Quick setup, temporary access     |

SSH key authentication is recommended for security and convenience.

## Set up SSH access

Before connecting, [add your SSH public key to the Credentials page](https://docs.runpod.io/get-started/credentials#ssh-public-keys).

### Override your public key for a specific Pod

Runpod will attempt to automatically inject the public SSH keys added in your account settings for authentication when connecting using the [basic terminal method](#basic-ssh-with-key-authentication). If you prefer to use a different public key for a specific Pod, you can override the default by setting the `SSH_PUBLIC_KEY` [environment variable](https://docs.runpod.io/pods/templates/environment-variables) for that Pod.

> **Warning**
>
> **Org Pods only:** SSH keys on org Pods are managed exclusively through [account settings](https://console.runpod.io/user/credentials). Runpod removes the `SSH_PUBLIC_KEY` environment variable, keys added manually to `authorized_keys`, and keys built into the image. Keys saved in account settings sync to running Pods within a minute.

## Basic SSH with key authentication

All Pods provide a basic SSH connection that is proxied through Runpod's systems. This method does not support commands like SCP (Secure Copy Protocol) or SFTP (SSH File Transfer Protocol).

1. Ensure you have an [SSH public key added to your account](https://docs.runpod.io/get-started/credentials#ssh-public-keys).
2. Navigate to the [Pods page](https://console.runpod.io/pods) in the Runpod console. Select the Pod you want to connect to from the list to open its connection options.
3. In the Pod's **Connect** tab, copy the command listed under **SSH**. It should look something like this:

   ```sh
   ssh 8y5rumuyb50m78-6441103b@ssh.runpod.io -i ~/.ssh/id_ed25519
   ```

   > **Warning**
   >
   > If you saved your key to a custom location, use that specific path after the `-i` flag instead.
4. Run the copied command in your local terminal to connect to your Pod.

## Full SSH via public IP with key authentication

For full SSH capabilities, including SCP and SFTP for file transfers, you need to rent an instance that supports a public IP address and ensure an SSH daemon is running within your Pod.

If you're using a Runpod official template such as Runpod PyTorch or Stable Diffusion, full SSH access is already configured for you, so no additional setup is required.

However, if you're using a custom template, ensure that TCP port 22 is exposed and that the SSH daemon is running inside your Pod. If it isn't, add the Docker command below to your template. Or, if you already have a custom start command, replace `sleep infinity` at the end of your command with this one:

```sh
bash -c 'apt update; \
DEBIAN_FRONTEND=noninteractive apt-get install openssh-server -y; \
mkdir -p ~/.ssh; \
cd ~/.ssh; \
chmod 700 ~/.ssh; \
echo "$PUBLIC_KEY" >> authorized_keys; \
chmod 600 authorized_keys; \
service ssh start; \
sleep infinity'
```

> **Note**
>
> **Org Pods only:** Runpod does not inject `$PUBLIC_KEY` and removes keys written directly to `authorized_keys`. Add your SSH key to [account settings](https://console.runpod.io/user/credentials) instead. Keys sync to running Pods within a minute.

Once you're sure that the SSH daemon is running, you can connect to your Pod by following these steps:

1. Ensure you have an [SSH public key added to your account](https://docs.runpod.io/get-started/credentials#ssh-public-keys).
2. An SSH daemon must be started in your Pod. Runpod official templates, such as "Runpod PyTorch", often have this pre-configured. If you're using a custom template, ensure TCP port 22 is exposed and the SSH daemon is started. Refer to the [Use SSH guide](https://docs.runpod.io/pods/configuration/use-ssh) for commands to include in your custom Docker template.
3. Navigate to the [Pods page](https://console.runpod.io/pods) in the Runpod console. Select the Pod you want to connect to from the list to open its connection options.
4. In the Pod's **Connect** tab, copy the command listed under **SSH over exposed TCP**. It should look something like this:

   ```sh
   ssh root@213.173.108.12 -p 17445 -i ~/.ssh/id_ed25519
   ```

   > **Warning**
   >
   > If you saved your key to a custom location, use that specific path after the `-i` flag instead.
5. Run the copied command in your local terminal to connect to your Pod.

The SSH command above has the following structure:

```sh
ssh root@[POD_IP_ADDRESS] -p [SSH_PORT] -i [PATH_TO_SSH_KEY]
```

Where:

- `root`: Your assigned username for the Pod (typically `root`).
- `[POD_IP_ADDRESS]`: The public IP address of your Pod.
- `[SSH_PORT]`: The designated public SSH port for your Pod.
- `[PATH_TO_SSH_KEY]`: The local file path to your private SSH key.

## Troubleshooting SSH key authentication

If you're asked for a password when connecting to your Pod via SSH, this means something is not set up correctly. Runpod does not require a password for SSH connections, as authentication is handled entirely through your SSH key pair.

> **Tip**
>
> If your Pod is unreachable or stuck, run `runpodctl ssh info <pod-id>` to see the specific reason. See [Get SSH connection info](https://docs.runpod.io/runpodctl/reference/runpodctl-ssh#get-ssh-connection-info).

Here are some common reasons why this might happen:

- If you copy and paste the key *fingerprint* (which starts with `SHA256:`) into your Runpod user settings instead of the actual public key (the contents of your `id_ed25519.pub` file), authentication will fail.
- If you omit the encryption type at the beginning of your public key when pasting it into your Runpod user settings (for example, leaving out `ssh-ed25519`), the key will not be recognized.
- If you add multiple public keys to your Runpod user settings but do not separate them with a newline, only the first key will work. Each key must be on its own line.
- If you specify the wrong file path to your private key when connecting, SSH will not be able to find the correct key (`No such file or directory` error).
- If your private key file is accessible by other users on your machine, SSH may refuse to use it for security reasons (`bad permissions` error).
- If your SSH configuration file (`~/.ssh/config`) points to the wrong private key, you will also be prompted for a password. Make sure the `IdentityFile` entry in your config file matches the private key that corresponds to the public key you added to your Runpod account.

## Password-based SSH

To use this method, your Pod must have a public IP address and expose TCP port 22. SSH will be accessible through a mapped external port.

To quickly set up password-based SSH, run this command to download and execute a [helper script](https://github.com/runpod/pod-ssh-password/blob/main/passwordrunpod.sh) for password setup:

```bash
wget https://raw.githubusercontent.com/runpod/pod-ssh-password/main/passwordrunpod.sh && chmod +x passwordrunpod.sh && ./passwordrunpod.sh
```

> **Warning**
>
> While SSH operates on port 22 within your Pod, Runpod assigns a different external port for access. The setup script below automatically detects and uses the correct external port by referencing the `RUNPOD_TCP_PORT_22` environment variable.
>
> If you see the message `Environment variables RUNPOD_PUBLIC_IP or RUNPOD_TCP_PORT_22 are missing` when running the script, it means one or more of the required environment variables are not set. Please ensure you have met all the necessary requirements described above.

After running the script and entering a password, you'll see example commands for SSH or SCP which you can use to connect to your Pod and transfer files from your local machine:

```bash
========================================
SSH CONNECTION
========================================
Connect using: ssh root@38.80.152.73 -p 32061
Password: helloworld

========================================
FILE TRANSFER EXAMPLES (SCP)
========================================
Copy file TO pod:
scp -P 32061 yourfile.txt root@38.80.152.73:/workspace/

Copy file FROM pod:
scp -P 32061 root@38.80.152.73:/workspace/yourfile.txt .

Copy entire folder TO pod:
scp -P 32061 -r yourfolder root@38.80.152.73:/workspace/
```

## Video tutorial (Windows)

[Open the embedded media](https://www.youtube.com/embed/Q5r0SayNWg0)
