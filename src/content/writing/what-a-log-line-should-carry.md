---
title: 'What a log line should carry'
description: 'A keep-or-drop test for every log attribute, and the OpenTelemetry Collector processors that apply it before anything is stored.'
published: '2026-12-22'
draft: false
kind: article
---

In October I wrote a short note, [Every label rides on every log line](https://writing.yashverma.cloud/every-label-rides-on-every-log-line/). It came out of consolidating log routing onto OpenTelemetry, where the routing was the easy part and deciding what each record should carry was not. This is the longer version: the test I use for each attribute, where it applies in the collector, and how to keep the answer from going stale.

## Every label is paid for on every line

A log attribute looks free when you add it. It is one more key in a config file. But it is multiplied by every record that passes through, for as long as you keep those records.

There are two kinds of attribute in OpenTelemetry, and they cost differently. Log attributes belong to one record, so they travel with each one. Resource attributes describe what produced the record, such as the pod or the service. In the OpenTelemetry protocol, a batch of records from one resource shares a single copy of them.

That sharing helps on the wire. What happens after that depends on the backend, and some write the resource attributes onto every stored record. Check how yours stores them and what it bills for before you decide that resource attributes are cheap.

There is a second cost that never shows on a bill. When a line has forty fields, the person reading it at two in the morning has to find the four that matter.

## The test: who uses it?

For each attribute I ask one question: does anyone filter, group or alert on it?

- **Filter.** Someone types it into a search. Namespace and service name nearly always pass.
- **Group.** A dashboard or a query splits by it. Deployment name often passes here.
- **Alert.** A rule matches on it, or routes by it.

If the answer is yes, it stays, and I want to be able to name the query, the dashboard or the rule. "Someone might need it" is not a name.

If the answer is no, it goes. So does an attribute that repeats what another one already says. A node's hostname and its node name are often the same string under two keys.

I allow one exception: attributes you read rather than query. A trace ID may never appear on a dashboard, but it is how you get from a log line to the request behind it. The same goes for a pod name during an incident. If an attribute is the link to the next step in an investigation, it has a user.

## Enrichment you can turn on, and enrichment you need

Most of the excess does not come from application code. It comes from enrichment, because enrichment is so easy to switch on.

The Kubernetes attributes processor adds six attributes by default: namespace, pod name, pod UID, pod start time, deployment name and node name. That is a reasonable starting set, not a decision about your logs. The resource detection processor adds cloud and host details on top, depending on which detectors you list.

The cheapest attribute to remove is the one you never add. So before trimming anything, I would set the list at the source:

```yaml
processors:
  k8s_attributes:
    extract:
      metadata:
        - k8s.namespace.name
        - k8s.deployment.name
        - k8s.pod.name
```

Older configs spell this processor `k8sattributes`. Resource detection has a similar control: each detector takes a `resource_attributes` block where a single attribute can be set to `enabled: false`.

## Trimming in the collector

Some attributes arrive already attached, from an SDK, a library or a logger. Those need removing in the pipeline, and the collector is a good place to do it because every log passes through it. You fix it once there, instead of in every service.

In my October note I named the resource processor for this. Its documentation now says it has been superseded by the transform processor and recommends migrating, so for anything new I would go straight to transform. It handles both resource attributes and log attributes:

```yaml
processors:
  transform/trim:
    error_mode: ignore
    log_statements:
      - delete_key(resource.attributes, "process.command_line")
      - delete_key(log.attributes, "thread.name")
```

There is also `keep_keys`, which removes everything except the keys you list. It is stricter, and it will silently drop the useful attribute a team adds next month. I prefer deleting by name until the list is stable.

The filter processor answers a different question: not what a line should carry, but whether the line should exist at all. Health checks are the usual example:

```yaml
processors:
  filter/health:
    error_mode: ignore
    log_conditions:
      - log.attributes["url.path"] == "/healthz" and log.severity_number > SEVERITY_NUMBER_UNSPECIFIED and log.severity_number < SEVERITY_NUMBER_WARN
```

The middle condition matters. A record with no severity set has the number 0, which is also lower than a warning. Without that check, the filter would drop every health line whose severity was never parsed, including the failures.

Three things to watch:

- **Order.** Processors run in the order the pipeline lists them. Enrich first, then filter, then trim, so that a filter can still use an attribute you are about to delete.
- **Metrics.** Keep these statements on logs. Resource attributes are part of a metric's identity, so deleting one there can merge separate series and make the rates wrong.
- **Dropped is dropped.** A filtered line cannot be brought back. Try the change on one low-risk service first, and treat these snippets as a starting point to test against your own data.

## A review you can repeat each quarter

The list goes stale. Dashboards get deleted, alerts move, and a new library starts sending fields nobody asked for. I would put a short review in the calendar:

1. Take a sample of recent log records from a few services and list every attribute on them.
2. Search your dashboards, alert rules and saved queries for each name.
3. Mark each attribute keep or drop. Beside every keep, write who or what uses it.
4. Drop in small batches, and wait before the next one so that anyone who misses a field has time to say so.
5. Keep the list in git next to the collector config, so the next review starts from the last one.

The written reason is the part that lasts. A year from now nobody will remember why an attribute is there, and "used by the checkout error alert" settles it in a second.

A log line should carry what someone will use to find it, count it or act on it. Everything else is a cost you agreed to by default.
