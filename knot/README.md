# Knot

This folder records the configuration state of our self-hosted [Tangled](https://tangled.org) knot, which runs on a Raspberry Pi. It is not a setup guide. For that, see the [upstream guide](https://tangled.org/docs/knots/self-hosting/).

This repo is public. Do not write IP addresses, hostnames, domains, tunnel IDs, account names, software versions, or secrets here. Use placeholders such as `<hostname>`.

## Raspberry Pi

- Model: Raspberry Pi 5 Model B, 8 GB RAM
- Storage: 128 GB SD card (no SSD)
- OS: Raspberry Pi OS, 64-bit
- Hostname: `<hostname>` (`<hostname>.local` on the local network)
- User: `<username>` (personal account)
- Password: in 1Password

## Claude account

Claude uses a separate account to manage the Pi.

- User: `<claude-username>`. Login is by SSH key only.
- Allowed keys: `~/.ssh/authorized_keys` in the home folder of that account (the same key as the personal account)
- `sudo` access: set in `/etc/sudoers.d/<claude-username>`. To stop it, delete that file.

## SSH

- Authentication: public key
- Key (on the Mac): `~/.ssh/knot` (public key: `~/.ssh/knot.pub`), type `ed25519`
- Key passphrase: in 1Password

## Docker

Container engine that runs the knot. Installed with `apt` from the Debian repos.

- Packages: `docker.io`, `docker-compose`
- Service: `docker`, starts at boot
- Data (images, containers): `/var/lib/docker`, `/var/lib/containerd`
- Config: `/etc/docker` (defaults, no changes). `/root/.docker/config.json` sets the ATCR helper for `atcr.io`.
- Commands need `sudo`. Do not add users to the `docker` group, because that group gives root access.

## ATCR helper

Signs Docker in to `atcr.io` (ATProto Container Registry), which has the knot image. Installed with the install script from `atcr.io/install`.

- Binary: `/usr/local/bin/docker-credential-atcr`
- Sign-in: personal ATProto account, approved in the browser. Saved in `/root/.atcr/device.json` (root only).
- Show the account: `sudo docker-credential-atcr status`
- To sign in again: `sudo docker-credential-atcr login`. Open `https://atcr.io/device?user_code=<code>`, because the link that the helper shows does not include the code.

## Knot server

One container that runs `knot-server`. It is public through the Cloudflare tunnel.

- Folder on the Pi: `/opt/knot`
- Container: `knot-knot-1`. It starts at boot (`restart: always`).
- Health check, on the Pi: `curl http://127.0.0.1:5555/xrpc/_health`
- Logs: `cd /opt/knot && sudo docker compose logs`
- Identity: `did:web:<knot-domain>`. A new domain makes a new identity.
- Image: `atcr.io/tangled.org/knot:latest`. The registry requires a login, see ATCR helper.
- `compose.yaml`: based on `knot2/compose.yaml` in the Tangled core repo
- `.env` (root only): public hostname, admin DID, contact email, master key and tunnel token
- Master key: in `.env`. A copy is in 1Password. If it is lost, the knot cannot control the repos.
- Data: `/opt/knot/knot2`, mounted as `/data`. The owner is UID 1000, which the container uses.
  - `repos/`: git repos and access rules
  - `lfs/`: large files and attachments
  - `sealed-keys`: signing keys, encrypted with the master key
  - `ssh_host_key`, `ssh_host_key.ssh-mldsa44-ed25519`: SSH host keys of the knot (the second one is post-quantum)
- Ports:
  - `5555` (HTTP): on the Pi only. The tunnel makes it public.
  - `2222` (git over SSH): on the local network
- Git object format: `sha1`, so that repos can sync with GitHub
- Backup: not set up yet. A full backup is the data folder and the master key.

## Cloudflare tunnel

Makes the HTTP port of the knot public, with no open ports on the router. Git over SSH does not go through it.

- Tunnel: `Raspberry Pi`, in the personal Cloudflare account. Made with the `cf` CLI.
- Route (set in Cloudflare, not on the Pi): `<knot-domain>` to `http://knot:5555`. All other requests get a 404.
- DNS: a proxied `CNAME` record for `<knot-domain>` that points to the tunnel
- Container: `knot-cloudflared-1`, image `cloudflare/cloudflared:latest`, in `/opt/knot/compose.yaml`
- Token: `TUNNEL_TOKEN` in `/opt/knot/.env`. It is a secret. Get it again with `cf tunnels token get <tunnel-id>`.
- The container has a fixed address on the Docker network. The knot trusts that address for the `x-forwarded-for` header, so that rate limits apply to each visitor.

## Git pushes from the Mac

The knot accepts pushes over HTTPS, through the tunnel. The settings are in the `.git/config` file of each repo. The `blue-report`, `bsky-rss`, `config`, `web` and `workers` repos have them.

- `origin`: fetches from GitHub. Pushes to GitHub and to the knot.
- `tangled`: fetches from the knot and pushes to the knot.
- Sign-in: the `tangled` CLI is the git credential helper for the knot. It gets a new token for each push.
- Hash format: SHA-1, the same as on GitHub
- Size limit: Cloudflare limits one upload to 100 MB on the Free and Pro plans. On the local network, SSH on port `2222` of the Pi does not have this limit.

## To do

- Set up backups of the data folder.

## Cleanup

Do these in order when the knot is no longer necessary. The steps on the Pi need the SSH key, so do them first.

On the Pi:

- Copy any git repos that you want to keep from the Pi
- Stop and remove the knot. This deletes all repos and the master key: `cd /opt/knot && sudo docker compose down`, then `sudo rm -rf /opt/knot`
- Remove the ATCR helper: `sudo docker-credential-atcr logout`, then `sudo rm -rf /usr/local/bin/docker-credential-atcr /root/.atcr /root/.docker/config.json`. Then revoke the device in the ATCR account.
- Remove Docker from the Pi, if you keep the Pi. This deletes all containers and images: `sudo apt purge --autoremove docker.io docker-compose`, then `sudo rm -rf /var/lib/docker /var/lib/containerd /etc/docker`
- Remove the Claude account from the Pi, if you keep the Pi: `sudo rm /etc/sudoers.d/<claude-username>`, then `sudo deluser --remove-home <claude-username>`
- Erase the storage of the Pi, if you do not keep the Pi

In Cloudflare:

- Delete the `CNAME` record for `<knot-domain>`
- Delete the `Raspberry Pi` tunnel, after its container stops

On the Mac (remove the passphrase before you delete the key, because the command reads the key file):

- Remove the passphrase from the macOS Keychain and the key from the SSH agent: `ssh-add --apple-use-keychain -d ~/.ssh/knot`
- In each repo that pushes to the knot, remove the knot push address from `origin`, the `tangled` remote and the `credential` section for the knot: `git config --unset-all remote.origin.pushurl`, `git remote remove tangled`, then `git config --remove-section credential.https://<knot-domain>`
- Sign out of the `tangled` CLI: `tangled auth logout`
- Delete the SSH key: `rm ~/.ssh/knot ~/.ssh/knot.pub`
- Remove the `Host` block for the Pi from `~/.ssh/config`
- Remove the Pi from `~/.ssh/known_hosts`: `ssh-keygen -R <hostname>.local`
- Delete the Pi password, the key passphrase and the knot master key from 1Password
