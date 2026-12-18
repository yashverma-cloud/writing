---
title: 'Helm 3 has no more minor releases'
description: 'Helm 3 now gets security patches only, until 10 February 2027. Helm 4 is the active line.'
published: '2026-12-04'
draft: false
kind: note
---

If your pipelines still pin Helm 3, the clock now has a date on it: 10 February 2027.

Helm's release notes now say it plainly: there will be no further Helm 3 minor releases. The 3.22 line was the last one with features. Until 10 February 2027, Helm 3 gets security patches only. After that, nothing.

The part that matters for platform teams is what "security only" leaves out. No backported features, and no updates to the Kubernetes client libraries. Every Kubernetes upgrade you take from here widens the gap between your clusters and the Helm binary that deploys to them.

Helm 4 is the active line. 4.3.2 is current, 4.3.3 is scheduled for 9 December, and 4.4.0 for 13 January. The maintainers say charts that deploy with Helm 3 should deploy with Helm 4, and that existing releases should generally upgrade.

"Should" is the word I would test. This month I would find every place a Helm version is pinned, in CI images, setup steps and container builds, run one pipeline on Helm 4 against a non-production cluster, and check every flag your scripts pass against helm upgrade --help on the new version before switching anything for real.
