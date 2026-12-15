---
layout: post
title: "AliasVault: One Identity Per Website, in a Vault You Host"
date: 2026-12-15
tags:
  - self-hosting
  - privacy
  - password-manager
  - email
author: Taylor
description: "With AliasVault you can give every website its own email address and password, and read the mail in one encrypted vault on a server you run."
---

With AliasVault you can give every website its own email address and password, and read the mail in one encrypted vault on a server you run.

## TL;DR

[AliasVault](https://github.com/aliasvault/aliasvault) is a password manager that also hands out email aliases and runs its own mail server, so the mail for each alias lands in your vault. It is for anyone who signs up to dozens of sites with one real address and a few reused passwords. You can try it on the official cloud first, then host it yourself with Docker.

![Responsive web app](/assets/posts/aliasvault-one-identity-per-website-in-a-vault-you-host.jpg)
*Image from the [AliasVault README](https://github.com/aliasvault/aliasvault#readme), AGPL-3.0.*

## One address, forty shops

Most of us sign up to new sites with the same email address and a password that is a variation on one we already use. The result is predictable: the newsletters never stop, the address ends up in marketing databases, and when one of those sites leaks its user table, your real address is in the dump.

The usual fix is two tools: a password manager for the passwords, and an alias or forwarding service for the addresses. That works, but the two don't know about each other, and the mail still passes through somebody else's inbox. And after a leak you often can't tell which site gave you away.

## What it is like to use

AliasVault treats every website as an identity: a username, a strong generated password and a random email address that belongs to that site alone.

### Signing up somewhere new

You create a new identity in AliasVault and the browser extension fills the sign-up form with it. Extensions exist for Chrome, Firefox, Edge, Safari and Brave. The same vault is available as a web app and as native iOS and Android apps, which are also on F-Droid.

### Reading the mail

The confirmation link and later the newsletters arrive in the vault itself. The built-in mail server receives mail for your aliases and encrypts it on arrival, so no outside mailbox is involved.

### Finding out who leaked you

Because each site only ever saw its own alias, an unexpected email tells you where it came from. If a message arrives at the address you made for one particular shop, that shop shared it or lost it.

### Moving in, and out

Export from 1Password, Bitwarden, Chrome, Dashlane, Firefox, KeePass, KeePassXC, Proton Pass or Strongbox, then import the file in the web app. Passwords, notes and 2FA codes come across. There is an export function too, so leaving is as possible as arriving.

### Passkeys, 2FA codes and offline use

You can create passkeys from the browser extension or the iOS and Android apps, and they sync to your other devices. One-time codes (TOTP) are generated in the same vault, so there is no separate authenticator app. In the browser extension and the mobile apps you can view and edit the vault with no connection; changes sync when it returns.

## Why it is worth a look

- **Encryption covers the mail too.** Vault contents and received emails are end-to-end encrypted, and the project names AES-256-GCM. The master password never leaves your device.
- **It runs where you are.** Native mobile apps, browser extensions and a web app all talk to the same vault, and importing from nine other password managers is built in.
- **It moves quickly.** The server code is AGPL-3.0, and releases come every two to three weeks.

## Running it

The quickest way to see whether it suits you is the official cloud version at [app.aliasvault.com](https://app.aliasvault.com), which needs nothing hosted.

To host it yourself, the project recommends the install script for a VPS. It needs 1 vCPU, 1 GB RAM, 5 GB of free disk (16 GB recommended), Docker 20.10 or newer and 64-bit Linux.

1. Download the install script from the latest release.

   ```bash
   curl -L -o install.sh https://github.com/aliasvault/aliasvault/releases/latest/download/install.sh
   ```

2. Make it executable.

   ```bash
   chmod +x install.sh
   ```

3. Run it. This creates the `.env` file, pulls the Docker images and starts the AliasVault containers, with automatic SSL.

   ```bash
   ./install.sh install
   ```

4. Check that the containers are up.

   ```bash
   docker ps
   ```

On a NAS or in a homelab where SSL is already handled, there is a single-container Docker Compose setup instead. Both routes are covered in the [installation guide](https://docs.aliasvault.com/installation).

## Where it falls short

AliasVault is still before a 1.0 release. Family and team sharing is on the roadmap but not built, so a household that wants shared vaults can't have them yet. The same goes for FIDO2/WebAuthn hardware key support. Saving credentials while you browse and full feature parity between the mobile apps and the web app are also still listed as work in progress.

The project also plans optional paid Premium and Family plans on its cloud after 1.0, for higher limits, automatic snapshots and custom domains. The maintainers say the core product stays free, in the cloud and self-hosted.

## What to do next

Open the [cloud version](https://app.aliasvault.com), create a vault and sign up to one throwaway service with a fresh alias. If you like it, follow the [installation guide](https://docs.aliasvault.com/installation) to host your own. The [security whitepaper](https://docs.aliasvault.com/security-whitepaper) describes the design and threat model, the [roadmap](https://github.com/aliasvault/aliasvault/issues/731) shows what is coming, and the [project's website](https://www.aliasvault.com) and [Discord](https://discord.gg/DsaXMTEtpF) are the places to ask questions.

*An overview based on the project's own documentation as of [0.32.0](https://github.com/aliasvault/aliasvault/releases/tag/0.32.0) (2026-11-30), not a hands-on review.*
