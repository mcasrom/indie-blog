---
title: "Running an indie observatory on a 4 GB VPS"
description: "What broke, what it cost and what I learned keeping a one-person OSINT observatory alive on a 4 GB VPS: silent 403s, cron without logs and RAM."
pubDate: 2026-12-29T09:10:00Z
source: "/posts/mantener-observatorio-indie-vps-4gb/"
image: "/en-indie-vps-og.png"
image_alt: "English OG card: Running an indie observatory on a 4 GB VPS."
tags: ["linux", "self-hosting", "indie", "sqlite", "operations"]
draft: false
---

*English summary of the Spanish article [Mantener un observatorio indie en un VPS de 4 GB](https://indie.pruebapublica.com/posts/mantener-observatorio-indie-vps-4gb/?utm_source=indie&utm_medium=en&utm_campaign=en-layer). The original includes the full architecture, incidents and limits.*

The first serious warning was not an algorithm error. It was a feed that had been returning `403` for days and a cron job that said everything had worked.

FIMI did not begin as a product. It began with a small question: can amplification of a topic be measured without turning the radar into a campaign detector? The answer fits on a 4 GB VPS, a SQLite database and a cron job every six hours. It also fits in a list of failures that do not always appear in the documentation.

## What FIMI is, in five lines

The full name is Observatorio de amplificación (FIMI). FIMI is the scope; the promise is smaller: measuring what content several accounts repeat, how and when.

It is not a news aggregator or a disinformation detector. A high band means **amplification**, not confirmed coordination. Attribution of authorship, intention or foreign dimension remains out of scope unless there is additional evidence and human review.

When I write this, the dashboard shows more than 320,000 events, 93 sources and nine topics. The exact number changes every six hours. That is the first maintenance lesson: a number without a date means nothing.

## The machine

The architecture is not exotic:

- A 4 GB VPS.
- SQLite as the database.
- A cron job that captures data and runs the pipeline every six hours.
- Nine topics, each with its own sources and window.
- A static dashboard and a public read-only API.
- Backups, logs and a checklist.

No Kubernetes, no managed queue and no on-call team. That is not a virtue by itself. It is a decision that has to be paid for in maintenance.

## What broke

### 1. The feed returning 403 in silence

The symptom was misleading: two sources with zero events. On the dashboard, “no activity”. It did not look like a failure; it looked like there was no news.

The cause was a `403`. Different sites block different user agents. `feedparser` does not always raise an exception: it returns an empty feed or an error that gets lost. If you do not check the HTTP code, silence looks like success.

The fix was to try two user agents, log every `status >= 400` and add a probe that distinguishes “live feed with no matches” from “dead feed”. A source can be perfectly alive and produce no events because its headlines do not match the topic keywords. That is not the same as being down.

**Lesson:** an empty feed is not a healthy feed. If you do not log HTTP, you do not know what is happening.

### 2. The cron job that died without saying so

Another day the daily report did not exist. The cron job had run. The script used `date -d "ayer"`; the server locale is `C`, not Spanish. With `set -e`, the failure killed the script before it wrote the file.

Nobody saw it because the cron line did not redirect output to a log. The process ended, the system kept going and the report simply did not appear.

The fix was epoch arithmetic, an output log and a watchdog that alerts when the file is missing. It is not elegant. It is what works.

**Lesson:** a cron job that does not write to a log is not working; it is failing silently.

### 3. The counter that counted twice

The access log said 990 requests where nginx had 762. The cursor was stored by file name. nginx rotates by renaming (`access.log` to `access.log.1`) and then reuses the path, so the day was read again in full and the old row was overwritten.

The correct key was the inode, not the name. For `.gz` files, `content_mtime` had to be added because compression changes the inode. After that, reindexing and comparing against the raw log, day by day.

**Lesson:** a cursor based on a mutable key is not a cursor. Check the database against the raw source before trusting any derived percentage.

## What else the project teaches

A one-person project does not fail because of its algorithm. It fails because of a broken feed, a cron without a log or a stage that needs more RAM than the machine has. The figures that matter are not the clusters: they are the sources that breathe, the logs that exist and the backups that can be restored.

FIMI measures amplification over weeks, not real-time coverage or attribution. The blind validation found coordination in 3 of 36 evaluable cases (8.3%; 7.5% if doubtful cases count as “no”), and the labels came from one reviewer without Cohen's kappa. It is a baseline, not a guarantee.

## When I would not recommend it

I would not recommend it if you need real time, complete social-media coverage or a quick answer to “is this a campaign?”.

Nor if you do not want to maintain feeds, cron jobs and backups, or if you expect a product with support and an SLA.

It is useful for following a topic over weeks, seeing what gets amplified, downloading evidence and comparing cycles. It is not a detector. It is an instrument.

## What I would do differently

If I built it again, I would start with maintenance, not clustering:

- One topic at a time. Measure peak memory before adding the next one.
- A RAM budget per topic and a hard limit.
- Source health from day one: HTTP, last item, matches and silence.
- A log per cron job and a watchdog for everything that should appear.
- A runbook and a backup restore test before scaling.
- Fewer self-assessment tables and more things the reader can actually run.

FIMI is indie not because it is small or AGPL-licensed. It is indie because every piece has a name, a log and a person behind it. And because the real cost is not the server: it is not letting silence be mistaken for everything working.

*Note on production: adapted from the Spanish original with AI assistance for drafting and cross-checking, under human editorial supervision. The figures and limits should be read with the original analysis. M. Castillo · indie.pruebapublica.com*
