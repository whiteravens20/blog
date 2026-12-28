---
layout: post
title: "Krayin: A Self-Hosted CRM for Teams Tired of Spreadsheets"
date: 2026-12-22
tags:
  - self-hosting
  - crm
  - open-source
author: Taylor
description: "Krayin is an MIT-licensed CRM you host yourself, giving a small team one place for contacts, leads, follow-ups and its own custom fields."
---

Krayin is an MIT-licensed CRM you host yourself, giving a small team one place for contacts, leads, follow-ups and its own custom fields.

## TL;DR

[Krayin](https://github.com/krayin/laravel-crm) is a free, MIT-licensed CRM built on Laravel and Vue.js, for small companies, agencies and clubs that want their customer data on a server they control. It keeps contacts, leads, products and logged activities behind one admin panel, with custom fields and per-user roles. There is a live demo you can click through before you install anything.

![enter image description here](/assets/posts/krayin-a-self-hosted-crm-for-teams-tired-of-spreadsheets.png)
*Image from the [Krayin README](https://github.com/krayin/laravel-crm#readme), MIT.*

## Who called whom, and what did we promise?

A lot of small teams run their customer relationships on a spreadsheet, a shared inbox and somebody's memory. It works until the person who remembers is away. Then whoever picks up a lead has to ask around: who spoke to this customer last, and what was agreed?

A CRM fixes that, but renting seats in a hosted one is not for everybody. Some teams don't want a per-user bill. Others don't want customer details sitting on someone else's servers. Krayin is the self-hosted option for that situation.

## What using it is like

You log in to the admin panel at `/admin/login` and land on a dashboard. From there the work is spread over a few things.

### Contacts and organizations

The people and organizations you do business with live in contact records, in one place instead of three spreadsheets.

### Leads and products

You track leads, and you manage the products and services your company offers. Products can be attached to a lead, so a lead shows what the customer is actually interested in.

### Activities

Meetings, calls and notes are logged as activities. The point is the one from the situation above: the next person doesn't need to ask who talked to the customer, because it is written down.

### Your own fields

Krayin supports custom attributes on records. If your company describes customers with fields no stock form has, you add them, and the CRM follows your vocabulary instead of the other way round.

### Roles

The access control list lets you give each user a role, so people see only the records they should. That matters as soon as the team includes someone who shouldn't browse every customer.

### Email

Krayin can parse incoming email through Sendgrid, so messages can be turned into CRM data rather than staying in an inbox.

## Why it is worth a look

- **The licence.** MIT, and the project says it will always be free.
- **Custom attributes and role-based access are core features**, not paid add-ons.
- **It can be extended.** It is modular and built on Laravel and Vue.js, so a PHP developer can change it. Separate extensions exist for WhatsApp lead capture, VoIP calls and multi-tenant SaaS use.

## Running it

Start with the [live demo](https://demo.krayincrm.com). It costs an evening less than an install does.

To host it yourself, you need Apache 2 or NGINX, PHP 8.3 or higher, Composer 2.5 or higher, and either MySQL 8.0.32+ or MariaDB 11.4 LTS+ (11.8 LTS recommended). The project asks for 3 GB of RAM or more.

The install itself is short: create the project with Composer, set `APP_URL` to your domain in the `.env` file, fill in the Mail and Database parameters there, then run the installer:

```
php artisan krayin-crm:install
```

The exact steps are in the [documentation](https://devdocs.krayincrm.com), and there is a [Docker installation guide](https://devdocs.krayincrm.com/2.0/introduction/docker.html) if you prefer containers. Before going to production, drop the developer dependencies:

```
composer install --no-dev
```

To see it working, open `https://your-domain/admin/login`. If you would rather not run it at all, the project also sells [managed cloud hosting](https://krayincrm.com/crm-cloud-hosting).

## Where it falls short

- **It is a PHP stack with real requirements.** 3 GB of RAM, a recent PHP and a recent MySQL or MariaDB are more than a tiny VPS offers by default.
- **The first login is a published default.** The documented admin account is `admin@example.com` with the password `admin123`. Change it straight away, before the instance is reachable by anyone else.
- **Not everything is in the base install.** WhatsApp, VoIP and multi-tenant SaaS are separate extensions.

## What to do next

Click through the [demo](https://demo.krayincrm.com), then read the [documentation](https://devdocs.krayincrm.com) when you are ready to install. Questions and feature requests go to the [Krayin forum](https://forums.krayincrm.com/), and the code is on [GitHub](https://github.com/krayin/laravel-crm). The project's homepage is [krayincrm.com](https://krayincrm.com).

*An overview based on the project's own documentation as of [v2.2.8](https://github.com/krayin/laravel-crm/releases/tag/v2.2.8) (2026-11-06), not a hands-on review.*
