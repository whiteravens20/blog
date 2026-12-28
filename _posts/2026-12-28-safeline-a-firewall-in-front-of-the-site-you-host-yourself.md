---
layout: post
title: "SafeLine: A Firewall in Front of the Site You Host Yourself"
date: 2026-12-28
tags:
  - self-hosting
  - security
  - privacy
author: Taylor
description: "SafeLine is a self-hosted web application firewall that filters attacks, bots and request floods on your own server before they reach your site."
---

SafeLine is a self-hosted web application firewall that filters attacks, bots and request floods on your own server before they reach your site.

## TL;DR

[SafeLine](https://github.com/chaitin/SafeLine) is a web application firewall that runs as a reverse proxy on your own machine, for anyone who puts a website or web app on the open internet. Visitors pass through it before they reach your server, and it blocks malicious requests, bots and floods of traffic. The free edition covers a lot, but it is limited to 10 apps.

![Image from the SafeLine README](/assets/posts/safeline-a-firewall-in-front-of-the-site-you-host-yourself.png)
*Image from the [SafeLine README](https://github.com/chaitin/SafeLine#readme), GPL-3.0.*

## What your logs are telling you

Put a site on a public IP and within hours the access log fills with requests nobody asked for: scanners probing for known holes, scrapers pulling every page, something guessing passwords on your login form. This happens to a personal blog, a small shop and a team's internal tool that happens to have a public address.

Most people deal with it in one of three ways. They live with the noise, they patch the app and hope, or they hand all their traffic to a third-party cloud service that filters it for them. SafeLine is for the person who wants that filtering layer, but on their own machine.

## What it is like to use

SafeLine sits between the internet and your web app. You add the app to SafeLine as a protected application, and from then on visitors go through the firewall before they reach the server behind it. Each protection below is something you switch on for a site.

### Attacks are blocked, visitors are not

Requests carrying SQL injection, XSS, command injection, SSRF or path traversal are stopped at the firewall. An ordinary visitor loading a page does not notice anything: the request goes through and the page comes back.

### Rate limiting

You define a limit, and a client that exceeds it is throttled. That is the answer to someone hammering your login form with guesses, and to a sudden surge of traffic that your small server would rather not serve.

### Anti-bot challenge

Turn it on for a site and human visitors are let in, while crawlers and bots are blocked. If your complaint is scrapers eating bandwidth, this is the switch to look at.

### Authentication challenge

Turn it on and visitors must enter a password or they are blocked. It is a quick gate for a page that was never meant to be public, such as a staging site or a tool you only share with a few people, without adding a login system to the app itself.

### Dynamic protection

With this on, the HTML and JavaScript your server sends are encrypted differently on every visit. A scraper that fetches the page does not get plain page code.

## Why it is worth a look

- **A published comparison.** In the project's own test on 33,669 samples, SafeLine in Balance mode detected 71.65% of attacks with a 0.07% false-positive rate. ModSecurity at level 1 detected 69.74% with 17.58% false positives. The numbers come from the project's own evaluation, not an independent one.
- **It is widely used.** The project reports over 700,000 installations worldwide.
- **It plugs into other things.** There are plugins for [Ingress-NGINX](https://github.com/chaitin/SafeLine/blob/main/sdk/ingress-nginx/README.md) and [Kong Gateway](https://github.com/chaitin/SafeLine/blob/main/sdk/kong/Readme.md), and an [MCP server](https://github.com/chaitin/SafeLine/blob/main/mcp_server/README.md) for AI-assisted management.
- **The free edition is not a stub.** The Personal edition includes the semantic detection engine, rate limiting, website identity authentication and Web ACLs.

## Running it

Start with the [live demo](https://demo.waf.chaitin.com:9443/) to see the interface before you install anything.

When you want your own, the project describes setup as a single command, and the [install guide](https://docs.waf.chaitin.com/en/GetStarted/Deploy) has it. After that you add your site as an application, which the [configuration page](https://docs.waf.chaitin.com/en/GetStarted/AddApplication) walks through, and traffic to that site is proxied through SafeLine.

## Where it falls short

- The free Personal edition is limited to 10 apps. The paid Lite plan ($10 a month) raises that to 20 and adds geo-blocking, attack log export and Discord or Telegram notifications.
- Upstream load balancing and custom interception pages need the Pro plan ($100 a month).
- The detection figures above are the project's own test results.
- If you are in mainland China, the international version may fail to connect to the project's cloud services. The project points you to a separate Chinese-language install guide.

## What to do next

Open the [live demo](https://demo.waf.chaitin.com:9443/) and click around. If it looks like what you need, follow the [install guide](https://docs.waf.chaitin.com/en/GetStarted/Deploy), then add one site and try the anti-bot challenge on it. Questions go to the project's [Discord](https://discord.gg/SVnZGzHFvn), where the core team is marked with a STAFF role, or to [GitHub issues](https://github.com/chaitin/SafeLine/issues).

*An overview based on the project's own documentation as of [v9.4.7](https://github.com/chaitin/SafeLine/releases/tag/v9.4.7) (2026-11-23), not a hands-on review.*
