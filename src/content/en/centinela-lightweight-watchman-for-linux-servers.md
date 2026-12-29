---
title: "Centinela: building a lightweight watchman for Linux servers"
description: "I am building Centinela, a lightweight technical monitoring tool for Linux servers. What it does, what it does not do and what kind of technical review I am looking for."
pubDate: 2026-12-29T09:15:00Z
source: "/posts/centinela-vigilante-ligero-servidores-linux/"
image: "/en-centinela-og.png"
image_alt: "English OG card: Centinela, building a lightweight watchman for Linux servers."
tags: ["linux", "self-hosting", "security", "monitoring", "centinela"]
draft: false
---

*English summary of the Spanish article [Centinela: construyendo un vigilante ligero para servidores Linux](https://indie.pruebapublica.com/posts/centinela-vigilante-ligero-servidores-linux/?utm_source=indie&utm_medium=en&utm_campaign=en-layer). The original contains the full explanation and contact details.*

Running your own server has a part that is not always visible: watching what happens when you are not there.

SSH access, authentication attempts, web activity, services that stop responding, open ports, certificates about to expire, pending updates. Many small signals that, taken one by one, seem unimportant, but together help explain the state of an infrastructure.

That need is where **Centinela** comes from: a lightweight technical monitoring project I am developing within Prueba Pública. It does not aim to be a SIEM, a SOC or a cybersecurity platform that promises to protect everything. Its purpose is more concrete: observe, collect technical signals, identify behaviour that deserves attention and present the information in a comprehensible way.

## What Centinela is

Centinela is a technical monitoring tool initially aimed at Linux servers. Its philosophy is simple: use the information the server already produces, process it and turn it into a joint view of its activity and state.

I have built it with a lightweight architecture using Python, SQLite and operating-system services. It currently runs on Ubuntu/Debian and integrates with common administration and web-hosting tools.

## What it can do today

- **SSH monitoring:** collects information about administrative access, authentication attempts and activity that may need review.
- **fail2ban integration:** observes signals related to access-protection and blocking mechanisms.
- **Web activity:** analyses nginx logs to identify anomalous activity, automated exploration and certain access patterns.
- **Technical inventory:** checks ports, services, domains, certificates and components present on the server.
- **Application monitoring:** integrates information from PM2 processes and Docker containers.
- **Event correlation:** groups related signals so every request or log line is not treated as an independent incident.
- **Alerts and reports:** Telegram notifications, periodic summaries and event history.
- **External availability check:** an independent Cloudflare Workers component periodically checks whether selected web services are reachable and can send email notifications when a service goes down or recovers.

That last function matters: if the monitored server stops responding, the external check can keep running from an independent infrastructure.

## A defensive tool, not magic

Centinela does **not** automatically block attackers, replace a firewall, act as antivirus or EDR, or guarantee that an infrastructure is free of intrusions. It does not provide permanent human monitoring, and it does not yet have a multi-tenant architecture ready to sell automated independent installations.

A suspicious signal does not necessarily mean an attack. Separating false positives from real incidents remains a central task.

## What I am looking for

Centinela has grown from real server-administration needs. There is already a working implementation, technical documentation, automated tests and several deployed components. But developing a tool and proving it is useful to other people are different things.

I want to contrast the work with system administrators, Linux users and defensive-security professionals who can question decisions, detect limitations and propose improvements. I am not looking for people to say the idea is interesting. I am looking for honest technical opinions.

Useful areas include Linux server administration (especially Debian and Ubuntu), nginx and web services, Python and automation, Docker, defensive cybersecurity and log analysis, monitoring and observability, and software testing and technical documentation. You do not need to master all of them; someone who administers their own VPS can make valuable observations.

## What I propose — and what I am not asking yet

The first collaboration would be an independent technical review with a small group of two or three people over roughly four to six weeks. Possible tasks:

- Review the architecture and approach.
- Evaluate whether alerts are useful.
- Identify false positives.
- Check whether reports are clear.
- Examine installation and maintenance.
- Look for security or privacy problems.
- Propose justified improvements.

The first phase would work on documentation, architecture and a controlled environment, without access to production servers or private information.

I am **not yet asking people to install Centinela on their own VPS**. Before that, I want a clean installable and removable package tested on a clean server, and a clear description of what data it collects and what it does not. If the first review makes sense, the next step would be a scoped laboratory installation.

Collaboration is voluntary and unpaid. The scope of each contribution would be agreed beforehand, and contributions would be credited only with the contributor's express consent. I do not want to create an artificial community or gather developers without a concrete task.

## Open to criticism

There are many monitoring and security tools. Some are extremely complete, but can be complex or excessive for someone running a small infrastructure. Centinela explores another approach: lightweight, comprehensible supervision focused on what deserves the administrator's attention.

I do not yet know how far it is worth taking it. Some features may be simplified, others may disappear and others may evolve. I may also discover that some architectural decisions are unsuitable for external installations. That is part of this phase.

If you administer Linux servers, work with web infrastructure or have experience in defensive cybersecurity and want to examine a tool in development, you can write to me through the [indie contact form](https://indie.pruebapublica.com/contacto/). A brief note about your experience and the kind of collaboration you could offer is enough.

No applause needed: I am looking for criteria, experience and tests that help make Centinela genuinely useful.

*Note on production: adapted from the Spanish original with AI assistance for drafting and cross-checking, under human editorial supervision. Centinela is a personal development within Prueba Pública; its capabilities and limits are described as of today, not as future promises. M. Castillo · indie.pruebapublica.com*
