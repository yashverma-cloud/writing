---
title: 'Three reads before you touch the NodePool'
description: 'When a pod stays Pending on a Karpenter cluster, I read its events, then the NodeClaims, then the NodePool limits, before I change any NodePool.'
published: '2026-12-01'
draft: false
kind: note
---

A pod stuck in Pending is rarely fixed by editing the NodePool first.

When a pod waits on a cluster that runs Karpenter, the tempting move is to open the NodePool and widen it. I read three things first, in this order.

First, the pod's events. `kubectl describe pod <pod>` shows the scheduler's FailedScheduling message, and Karpenter adds its own warning that starts "Failed to schedule pod". An unmatched node selector, a taint with no toleration or an impossible affinity shows up here, and none of them is solved by a bigger NodePool. A Nominated event naming a NodeClaim means Karpenter has already acted.

Second, the NodeClaims. `kubectl get nodeclaims` shows whether Karpenter tried to launch anything. If it did, `kubectl describe nodeclaim <name>` shows which condition never turned true: Launched, Registered or Initialized. That points at capacity or node bootstrap, not at the NodePool spec.

Third, the limits. Once a NodePool reaches spec.limits, Karpenter stops launching, and the pod's event says the instance types exceed limits for the nodepool. `kubectl get nodepool <name> -o yaml` lets you compare spec.limits with status.resources.

Only when all three point at the NodePool do I change it. Each read rules out a cheaper explanation before anyone edits shared config.
