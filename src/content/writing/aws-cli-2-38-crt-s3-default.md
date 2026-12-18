---
title: 'AWS CLI 2.38 turns on the CRT S3 client by default'
description: 'From AWS CLI 2.38.0, aws s3 cp and sync can run on a different transfer engine without you changing a line.'
published: '2026-12-18'
draft: false
kind: note
---

From AWS CLI 2.38.0, aws s3 cp and sync can run on a different transfer engine without you changing a line.

The 2.38.0 changelog reads: "Enable the CRT S3 transfer client by default on all hosts." The default preferred_transfer_client is auto, and auto now picks the C-based CRT client for uploads, downloads and deletes on any machine, not only the large EC2 instance types it was tuned for. S3-to-S3 copies stay on the classic Python client.

Three things I would check in scripts. CRT ignores max_queue_size, and on most hosts a max_bandwidth setting or an upload from stdin (aws s3 cp - s3://...) keeps the command on classic, so a throttled CI job may not be using the client you think. Auto only picks CRT when no other CLI process is already using it, so parallel jobs on one runner can end up on different clients. And when the region you pass does not match the bucket's, CRT fails an upload it cannot replay from the start, where classic would redirect it.

The docs also say auto's rules may change between versions. If a script has to behave the same after every upgrade, pin it: aws configure set default.s3.preferred_transfer_client classic, or crt if you want the speed everywhere.
