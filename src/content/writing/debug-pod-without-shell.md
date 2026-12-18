---
title: 'Debug a pod with no shell, without rebuilding it'
description: 'Ephemeral containers first, a copy of the pod when it crashes on start, and a node shell only as the last resort.'
published: '2026-12-08'
draft: false
kind: note
---

A distroless container has no shell, so `kubectl exec` gets you nowhere. You don't need to rebuild the image to look inside it.

The first thing I reach for is an ephemeral container. `kubectl debug -it <pod> --image=busybox:1.36 --target=<container>` adds a temporary container to the running pod and attaches to it. The `--target` flag puts it in that container's process namespace, so `ps` shows the app's processes. Ephemeral containers have been stable since Kubernetes 1.25.

Three things to know before you rely on it. You need access to the `pods/ephemeralcontainers` subresource; permission to patch a pod is not enough. An ephemeral container can't be changed or removed once it is added, so it stays in the pod spec until the pod goes. And `--target` needs container runtime support; without it you may land in an isolated process namespace.

If the container crashes on startup, there is nothing to attach to. `kubectl debug --copy-to` makes a copy of the pod that you can change, and leaves the original alone.

The node is the last resort. `kubectl debug node/<node> -it --image=busybox:1.36` runs a pod in the node's network, PID and IPC namespaces, with its root filesystem mounted at `/host`. That includes credentials, so use it only on nodes you may inspect, and delete the node-debugger pod when you are done.
