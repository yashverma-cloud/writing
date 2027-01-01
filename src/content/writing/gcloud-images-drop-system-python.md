---
title: 'The gcloud Docker images no longer ship a system Python'
description: 'If a CI job sets CLOUDSDK_PYTHON=python3, a newer Google Cloud CLI image will break it.'
published: '2026-12-25'
draft: false
kind: note
---

If a CI job sets CLOUDSDK_PYTHON=python3, a newer Google Cloud CLI image will break it.

Since version 592.0.0, released on 3 November, the Debian-based Docker images no longer ship a system Python. gcloud, gsutil and bq run on the Python bundled with the CLI. The release notes are blunt about the side effect: with that variable set to python3, every call fails, because there is no python3 on PATH. The same goes for CLOUDSDK_GSUTIL_PYTHON and CLOUDSDK_BQ_PYTHON.

The fix is to unset all three. Then run `gcloud info --format="value(basic.python_location)"` inside the image to see which Python the CLI is using.

The second check is your own scripts. If a job uses the gcloud image and also runs a Python helper, that helper was relying on a Python the image no longer has. Install python3 on top, or give the script its own image. And if you pull a floating tag such as latest or slim, you may meet this on an ordinary rebuild, with nothing changed in your repo.

It is worth fixing even if your images are pinned. The 596.0.0 notes say that from February 2027 the CLI will use only its managed Python, whatever those variables say. An override that breaks a job today will soon do nothing at all, so this is a good time to delete it.
