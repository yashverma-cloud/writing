---
title: 'Break a Terraform lock only when it is orphaned'
description: 'Before terraform force-unlock, read the lock info and make sure nothing that held the lock can still be writing.'
published: '2026-12-15'
draft: false
kind: note
---

A Terraform state lock means someone else may be writing to that state. Breaking it is easy. Knowing it is safe is the work.

When a plan or apply fails on a lock, Terraform prints the lock info: ID, Path, Operation, Who, Version and Created. I read that before anything else. Who and Created usually tell the story: a CI job that is still running, or a laptop session that died an hour ago.

Then I check that the holder is really gone. Has the pipeline run that took the lock finished or been cancelled? Is the person named in Who still applying? If anything might still be writing, I wait. A -lock-timeout on the next run is a better answer than a forced one.

Only when nothing can still be writing do I run terraform force-unlock with that exact lock ID. It removes the lock for the current workspace and does not touch infrastructure. Then a plan before any apply, to see whether the interrupted run left the state behind what is really deployed.

The rule I keep: force-unlock is safe when the lock is orphaned, and dangerous when it is only inconvenient. Two writers on one state file is a far worse afternoon than a ten-minute wait.
