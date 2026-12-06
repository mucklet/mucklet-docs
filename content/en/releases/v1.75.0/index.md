---
title: "Release v1.75.0 – Analytics server"
linkTitle: "v1.75.0 – Analytics server"
slug: "v1.75.0"
date: 2026-12-05T12:00:00+02:00
description: "Centralized analytics for activity reports."
release: "v1.75.0"
draft: false
---

How many characters have been active over the last month, which rooms are most
popular, and what percentage are marked as away during a day? These are
questions that the new analytics server may answer.

(And no, we still don't store any communication!)

## Features

### Analytics server

Whenever a character's state changes - they wake up, move to a different
room, or are set as _away_ - that change is stored in the realm
database.

Years of stored character states have caused the realm database(s) to grow large
and cumbersome, which has led to slow restarts. To address this, a new central
analytics server has been created.

Each realm will transfer its old state history to the new analytics server,
leaving the individual realm databases more manageable and quicker to
restart, restore, and boot - a necessity for multi-realm functionality.

And in time, we will have nice graphs as well!

> [!NOTE]
>
> The analytics server stores only a subset of character states, such as name, idle level, or current room.
 >
> **No communication is stored. Ever. [^1]**

## Improvements

### MSSP service stuck in loop

A new realm database maintenance feature has been added which will help improve
database performance.

{{< github-issue repo="mucklet/mucklet-client" issue="535" >}}

## Fixes

### MSSP service stuck in loop

The MSSP service could end up in a loop that consumes all available CPU. This has been fixed.

### Script timers not firing

A race condition caused database index corruption, which led to
issues such as script timers not firing, and script commands not registering
properly.

The bug will be fixed in a future release, but the affected realm has
had its indexes rebuilt in the meantime.

[^1]: Ordinary communication is not persisted by default. Exceptions include in-game mail, which requires storage, and user reports in which a player has shared communication logs with the moderators. For more details, see Mucklet's [Privacy Policy](https://mucklet.com/policy/privacy.html).
