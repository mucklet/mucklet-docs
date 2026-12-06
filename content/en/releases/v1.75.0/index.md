---
title: "Release v1.75.0 – Analytics server"
linkTitle: "v1.75.0 – Analytics server"
slug: "v1.75.0"
date: 2026-12-04T18:31:00+02:00
description: "Centralized analytics for activity reports."
release: "v1.75.0"
draft: false
---

How many character have been active the last month, which rooms are most
popular, or how a big of a percentage are marked as away during a day? These are
things that the new analytics server may answer.

(And no, we still don't store any communication!)

## Features

### Analytics server

Whenever a character's state changes - they wake up, they move to a different
room, or they are set as _away_ - that change has been stored in the realm
database.

Years of stored character states have caused the realm database(s) to grow large
and cumbersome, which has lead to slow restarts. To solve it, a new central
analytics server has been created.

Each realm will transfer its old state history to the new analytics server,
which will leave the individual realm databases more managable and quicker to
restart, restore, and boot - a necessity for multi-realm functionality.

And in time, we will have nice graphs as well!

> [!NOTE]
>
> The analytics server only stores some a subset of the character states, such as name, idle level, or current room.
 >
> **No communication (except mail) is stored. Ever.**

## Improvements

### MSSP service stuck in loop

A new realm database maintenance feature has been added which will help improve
database performance.

{{< github-issue repo="mucklet/mucklet-client" issue="535" >}}

## Fixes

### MSSP service stuck in loop

The mssp service could end up in a loop that drains all CPU. This has been fixed.

### Script timers not firing

A race condition bug has caused database index corruption, which has lead to
issues such as script timers not firing, and script commands not registering
properly.

The bug will be fixed in upcoming release, but the affected realm has
had its indexes rebuilt in the meanwhile.
