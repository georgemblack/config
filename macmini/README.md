# Mac mini

This folder records the configuration state of the Mac mini. Claude keeps it up to date.

Use it to find what is installed, where it is, and how to remove it.

This repo is public. Do not write IP addresses, hostnames, domains, tunnel IDs, account details, or secrets here. Use placeholders such as `<tailnet-name>`.

Changes are logged at the end of this file.

## How to update this file

- Make one `##` section for each item (app, tool, setting, or service). Put new sections before the Changelog.
- Start with one line that says what the item is and why it is here.
- Then give bullets for what applies: how it was installed, where its files are (app, data, config, launchd plists), and which shell or config files it changes.
- End with a numbered **Remove** list that gives the steps to remove all of it.
- Check paths on the Mac before you write them. Use `~` for the home folder, not the full path.
- When you remove an item from the Mac, delete its section.
- Add one dated line to the Changelog for each change, newest first.

## Homebrew

Package manager. Most packages are installed with it.

- Prefix: `/opt/homebrew`
- List packages: `brew list`
- Remove a package: `brew uninstall <name>`
- Remove Homebrew: use the official uninstall script from the Homebrew install repo.

## Oh My Zsh

Zsh framework.

- Location: `~/.oh-my-zsh`
- Loaded from `~/.zshrc` (`export ZSH="$HOME/.oh-my-zsh"` and `source $ZSH/oh-my-zsh.sh`).
- Remove: run `uninstall_oh_my_zsh`. Then remove the lines above from `~/.zshrc`.

## Volta

Node.js version manager. Installed with Homebrew.

- Binary: Homebrew formula `volta`
- Data (toolchains, shims): `~/.volta`
- Shell setup: `~/.zshrc` adds `$HOME/.volta/bin` to `PATH`.
- Remove:
  1. `brew uninstall volta`
  2. `rm -rf ~/.volta`
  3. Remove the Volta lines from `~/.zshrc`.

## Rex

Terminal emulator. It has Tailscale built in. The Rex server is on the tailnet.

- App: `/Applications/Rex.app`
- Bundle ID: `com.superlogical.rex`
- Remove:
  1. Quit Rex and delete `/Applications/Rex.app`.
  2. Remove the Rex server device from the tailnet in the Tailscale admin console.
  3. Search for leftover files: `find ~/Library -iname '*superlogical*' -o -iname '*rex*' 2>/dev/null`

## Backblaze

Backs up the whole computer.

- Apps: `/Applications/Backblaze.app`, `/Applications/BackblazeRestore.app`
- Package data: `/Library/Backblaze.bzpkg`
- Launch daemon (backup service): `/Library/LaunchDaemons/com.backblaze.bzserv.plist`
- Launch agent (menu bar item): `/Library/LaunchAgents/com.backblaze.bzbmenu.plist`
- Preference pane: `/Library/PreferencePanes/Backblaze Settings Launcher.prefPane`
- Remove: use the uninstaller from Backblaze (the official one removes the items above). Then make sure that the items above are gone.

## Podman

Container engine. Installed with Homebrew.

- Binary: Homebrew formula `podman` (`/opt/homebrew/bin/podman`)
- Machines (VMs): none yet. List them with `podman machine list`.
- Config and data: none yet. If created, they are in `~/.config/containers` and `~/.local/share/containers`.
- Remove:
  1. Remove all machines: `podman machine rm <name>` for each one.
  2. `brew uninstall podman`
  3. `rm -rf ~/.config/containers ~/.local/share/containers`, if they exist.

## SSH key for GitHub

- Key: `~/.ssh/id_ecdsa` (public key: `~/.ssh/id_ecdsa.pub`)
- Config: `~/.ssh/config` has a `Host github.com` block that uses this key, adds it to the agent, and keeps the passphrase in the macOS Keychain.
- Remove:
  1. Delete the key from GitHub (Settings > SSH and GPG keys).
  2. Delete `~/.ssh/id_ecdsa` and `~/.ssh/id_ecdsa.pub`.
  3. Remove the `Host github.com` block from `~/.ssh/config`.
  4. Remove the passphrase entry from Keychain Access, if one exists.

## Changelog

- 2026-12-21: Added Podman (already installed).
- 2026-12-21: Started this record with the software already installed: Homebrew, Oh My Zsh, Volta, Rex, Backblaze, and the GitHub SSH key.
