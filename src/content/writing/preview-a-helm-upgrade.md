---
title: 'Preview a Helm upgrade before you run it'
description: 'helm diff catches the change you did not mean to make. Rollback on failure catches the one that did not work.'
published: '2026-12-29'
draft: false
kind: note
---

A Helm upgrade should not be the first time you see what it changes.

I treat it as two commands. The first is `helm diff upgrade`, from the helm-diff plugin. It renders the chart with your values and compares the result with the last deployed release. A one-line image bump should look like a one-line image bump. If more than that moved, I want to know why before going on.

By default the comparison is with the last release, not the live cluster. If someone may have edited resources by hand, add `--three-way-merge` and those changes show up too.

The second command is the upgrade itself, with the same chart version and the same values, plus `--rollback-on-failure`. On Helm 3 that flag was `--atomic`. Helm 4 still accepts the old name but marks it deprecated, so it is worth changing in your pipelines now. With it set, Helm waits for the resources to become ready, and if the upgrade fails it goes back to the last successful release. The `--timeout` default is five minutes, so raise it for a slow rollout.

The two cover different failures. The diff catches a change you did not mean to make. The rollback catches a change you meant that did not work. Neither one undoes a database migration that ran in a hook, so that still needs its own way back.
