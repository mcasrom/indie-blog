---
title: "Six filters for recommending indie software"
description: "The six questions I ask before recommending an indie tool: real problem, understandable code, portable data, no mandatory account, visible maintenance and personal use."
pubDate: 2026-12-29T09:05:00Z
source: "/posts/como-evaluar-herramienta-indie-6-filtros/"
image: "/en-indie-six-filters-og.png"
image_alt: "English OG card: Six filters for recommending indie software."
tags: ["indie", "linux", "ripgrep", "method"]
draft: false
---

*English summary of the Spanish article [Cómo decido si una herramienta indie merece la pena: 6 filtros](https://indie.pruebapublica.com/posts/como-evaluar-herramienta-indie-6-filtros/?utm_source=indie&utm_medium=en&utm_campaign=en-layer). The original includes the full argument and the ripgrep case.*

Recommending software is easy. Recommending it well is something else. A list of “cool tools” can be written in an afternoon; a recommendation that still makes sense two years later requires having used the tool, seen where it fails and decided whether those failures matter.

That is why I do not rate tools. I apply a filter of six questions. It is not a formula or a score: it is how I decide what enters this blog and what does not.

## The six filters

| # | Question | What it rules out |
|---|---|---|
| 1 | Does it solve a concrete problem? | Platforms that try to be everything and solve nothing completely |
| 2 | Can it be understood? | Opaque code, labyrinthine configuration, installation that does not fit on one screen |
| 3 | Does my data leave with me? | Closed formats, fake exports, provider lock-in |
| 4 | Does it work without a mandatory account or telemetry? | Compulsory sign-up, undeclared tracking |
| 5 | Is maintenance visible? | Projects abandoned without warning, releases without criteria |
| 6 | Have I used it myself? | Everything else: without real use there is no recommendation |

### 1. Does it solve a concrete problem?

The first question removes most of the noise. An indie tool does not need to be a platform: it needs to do one thing and do it well. `ripgrep` searches text in files. It does not pretend to be an IDE, a project manager or a search engine. That narrowness is an advantage: it can be understood, installed and explained in one sentence.

If justifying a tool requires describing five unrelated use cases, the problem is probably not solved: it is scattered.

### 2. Can it be understood?

Readable code, clear configuration, an installation that fits on one screen. `ripgrep` does this in an almost boring way: one binary, no mandatory configuration, `rg pattern` and little else to start. The documentation explains the options without forcing you to read a book before your first search.

“Understandable” does not mean “simple forever”. It means you can build a mental model of what it does and why, without becoming a specialist in the project.

### 3. Does my data leave with me?

A search utility has no data to hold hostage: it reads files and returns lines. In a feed reader, a note-taking app or a backup service, the question is decisive. If you cannot export in an open format and import into another tool, the problem is not the price: it is the exit.

This filter is not ideological. It is practical: a small project can disappear. If your data lives only inside it, the project's risk becomes your risk.

### 4. Does it work without a mandatory account or telemetry?

`ripgrep` asks for no email, opens no account and sends nothing anywhere. That is normal for a terminal utility, but not for everything presented as indie. If a tool requires registration to work, it had better justify it and say so before the download.

Telemetry is not automatically bad, but it must be **declared, optional and understandable**. What is not acceptable is discovering it in a network capture.

### 5. Is maintenance visible?

A one-person project can be perfectly maintained. What it cannot do is hide its state. I look at repository activity, whether issues get answers, whether releases have criteria and whether documentation keeps up with changes.

In `ripgrep`, maintenance is visible: an active repository, releases with notes and documentation that is updated. It does not take a team; it takes consistency.

### 6. Have I used it myself?

This filter is not negotiable. I do not recommend anything I have not installed, used and broken at least once. It sounds demanding, but it is the only way “worth it” can mean more than “I like how it sounds”.

I use `ripgrep` daily to search repositories, logs and notes. I do not recommend it because of a screenshot: I recommend it because it replaced combinations of `grep` and `find` that did the same with more friction.

## The ripgrep case, including its limits

After the six filters, `ripgrep` passes all of them. But an honest recommendation includes limits:

- **It is a terminal tool.** If you do not live in the terminal, the initial friction may not be worth it.
- **Its regex syntax is not PCRE.** It covers everyday use, but lacks backreferences and lookaround. Other tools exist for that.
- **It does not index.** It searches on the fly; on huge projects an index may be faster for some queries.
- **It does not replace `grep` in every script.** If a system only has POSIX utilities, `ripgrep` is absent and the script must keep working.

So the recommendation is conditional: **to search text in a code directory or logs, respecting `.gitignore` and without configuration, it is my first choice**. For someone who does not use the terminal, it is not.

## What this filter is not

It is not a score: there is no sum and no final grade. It is not a guarantee: a tool that passes the six filters today can be abandoned tomorrow. It is not a security audit: recommending is not certifying. And it is not a competition: passing the filter does not mean a tool is better than another for everyone.

It is a way of being explicit with the reader: **this is what I checked, this is what I did not, and these are the conditions under which I recommend it**.

*Note on production: adapted from the Spanish original with AI assistance for drafting and cross-checking, under human editorial supervision. M. Castillo · indie.pruebapublica.com*
