---
title: 'Karpenter 1.16 lets repair through a frozen budget'
description: 'Karpenter 1.16 reverses a 1.15 change: a disruption budget with no reasons no longer limits node repair.'
published: '2027-01-01'
draft: false
kind: note
---

Karpenter 1.16 reverses a change I wrote about in December: a disruption budget with no reasons no longer limits node repair.

In 1.15, a budget without reasons applied to everything, including the new Unhealthy reason. A nodes: "0" budget meant to freeze disruption also stopped Karpenter from repairing broken nodes. In 1.16 the same budget defaults to Empty, Drifted and Underutilized. Repair carries on through the freeze.

I think that is the better default. Most freezes are there to stop optional churn, not to keep a broken node running.

It does matter if you relied on the 1.15 behaviour. The default 10% budget no longer paces repair either. If a budget should limit or pause repair, add Unhealthy to its reasons. Two things sit outside that: Karpenter still repairs nodes that never finished initializing, because those skip budgets, and it still stops repairing a NodePool when more than 20% of its nodes are unhealthy.

Before upgrading, I would write the reasons out on every budget, so the manifest says what it means whatever the default is. That also avoids a GitOps diff when the API server fills them in. Upgrade the CRDs alongside the controller, because the new default lives there. And if you don't use the NodeRepair feature gate, which is still alpha, none of this changes how your nodes behave.
