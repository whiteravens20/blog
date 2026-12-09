---
layout: post
title: "Archivum Null: Send a File to Someone Who Won't Install Anything"
date: 2026-12-09
tags:
  - self-hosting
  - privacy
  - file-sharing
author: Taylor
description: "Archivum Null hands a file to someone who will only click a link: no account, no install, and the server never sees what it carries."
---

Archivum Null hands a file to someone who will only click a link: no account, no install, and the server never sees what it carries.

## TL;DR

[Archivum Null](https://github.com/whiteravens20/archivum-null) is anonymous, encrypted file sharing that runs in the browser, built by us at White Ravens. You pick a file, get a link, and the recipient opens it in any ordinary browser. It is for handing a file over, not for keeping it, and you can try it right now on the public demo.

![Archivum Null — anonymous encrypted file sharing with zero-knowledge vaults](/assets/posts/archivum-null-send-a-file-to-someone-who-wont-install-anything.png)
*Image from the [archivum-null README](https://github.com/whiteravens20/archivum-null#readme), MIT.*

## The hard part is the person on the other end

Sending a file is easy. Asking the other person to do something first is what makes it hard.

Croc and Magic Wormhole are good tools, but both ends need a command-line program. Most web uploaders that call themselves secure want a sign-in. Firefox Send used to do it with a browser and a link, and it is gone. So you end up walking someone through an install over the phone, or you give up and attach the file to an e-mail or a chat message, with whatever that implies for who else can read it.

We built Archivum Null for the case where the recipient will do exactly one thing: click a link.

## What you do

1. **Open the page and pick the file.** You can set how long the link lives and how many downloads it allows.
2. **Copy the link.** It looks like `/vault/{id}#KEY.FILENAME`. The page has already encrypted the file in your browser before anything was uploaded.
3. **Send the link by a channel you trust.** The link is the whole secret, so choose accordingly.
4. **The recipient opens it in a normal browser.** The file is decrypted there and saved. They create no account and install nothing, and neither do you.

When the link expires or the download limit is used up, the server deletes the encrypted file and its metadata.

## Why it works for this

- **The file is readable only in the browsers at the two ends.** The page generates a fresh AES-256-GCM key, encrypts the file in 5 MB chunks with the WebCrypto API, and uploads only ciphertext. The filename and type are encrypted inside it too.
- **The key travels in the link, not to the server.** It sits after the `#`, and browsers never send that part of a URL to the server. What the server holds is a random vault ID, the encrypted blob, timestamps and download counts.
- **There is nobody to identify.** No accounts, no cookies, no tracking, and no log of client IP addresses; rate limiting counts requests in memory only.

## What it does not do

Archivum Null is a hand-off, not storage. By default a link lives 7 days at most and a file is 100 MB at most; whoever runs an instance can change both. Anyone who has the link can decrypt the file, so a link pasted into a channel you do not trust is a file given away. The decryption code is served by the server, so a compromised server could serve a modified page that leaks the key. A compromised device or a malicious browser extension can read the key from the page as well. And the browser needs a secure context (HTTPS, or localhost) for the encryption to run at all, which matters mostly if you host your own copy.

## Try it

Start with the demo at [archivum.wrservices.link](https://archivum.wrservices.link). It runs the same image you would self-host, and uploads there expire automatically.

If you want your own copy, the local quickstart needs only Docker:

```bash
git clone https://github.com/whiteravens20/archivum-null.git
cd archivum-null
docker compose -f docker-compose.quickstart.yml up -d
```

Then open `http://127.0.0.1:3000` in your browser. The quickstart ships with a default admin password, `quickstart-change-me`. Change it before any real use.

For a public instance, the [hardening guide](https://github.com/whiteravens20/archivum-null/blob/dev/docs/HARDENING.md) covers the reverse proxy, the private tunnel and the rest of the checklist, and the [configuration reference](https://github.com/whiteravens20/archivum-null/blob/dev/docs/CONFIGURATION.md) covers the size and lifetime limits.
