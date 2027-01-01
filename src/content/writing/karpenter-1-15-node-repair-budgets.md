---
title: 'Karpenter 1.15 repairs nodes inside your disruption budgets'
description: 'Node repair is now a voluntary disruption in Karpenter 1.15, so a budget that freezes disruption now freezes repair too.'
published: '2026-12-11'
updated: '2027-01-01'
draft: false
kind: note
---

**Update, 1 January 2027:** Karpenter 1.16 reverses this. A budget with no reasons no longer limits node repair; if a budget should limit it, add `Unhealthy` to its reasons. The details are in [Karpenter 1.16 lets repair through a frozen budget](https://writing.yashverma.cloud/karpenter-1-16-node-repair-budgets/). What follows describes 1.15.

Karpenter 1.15 turns node repair into a voluntary disruption, and that changes what your disruption budgets do.

Until this release, Node Auto Repair (alpha, behind the NodeRepair feature gate) forcefully terminated an unhealthy node. In 1.15 it launches a replacement first, drains the node while respecting PDBs, and counts against NodePool disruption budgets under a new Unhealthy reason.

The catch is in budgets that list no reasons. Those apply to every reason, Unhealthy included. So a NodePool with a nodes: "0" budget, the usual way to freeze disruption, now stops repairing its nodes while that budget is active. To keep repair running, name the reasons you meant to block: Empty, Drifted, Underutilized. Repair also skips a node whose replacement cannot launch first, such as one in a full capacity reservation, unless you enable TerminateFirstRepair.

Two housekeeping items. The CRD adds Unhealthy to the budget reasons enum, so upgrade your CRDs alongside the controller. And the reason label on karpenter_nodepool_allowed_disruptions and karpenter_nodepool_nodes_consuming_budgets is now lowercase, so a dashboard or alert that filters on "Underutilized" quietly matches nothing.

Before upgrading, I would grep NodePools for a nodes: "0" budget with no reasons, and alert rules for a capitalised reason value. Both are one-line fixes once you know to look.
