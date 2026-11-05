# cloud-idle-report

> The resources nobody uses and everybody keeps paying for.

**Status:** 🚧 In development

## Overview

One idle-resource report across AWS, GCP, Azure and Hetzner: stopped instances still billing for disks, unattached addresses, empty load balancers.

## Features

- Four providers behind one command and one output format, instead of four consoles
- Catches stopped instances whose attached volumes and reserved addresses keep billing
- Finds unattached disks, unassociated static IPs, empty load balancers and idle NAT gateways
- Confirms "idle" against utilization metrics over a window, not just the resource's power state
- Monthly cost estimate per finding and per account, from published list prices
- HTML, CSV and JSON output plus an exit code, so it can drive a scheduled cleanup job

## Stack

Python + `boto3`, `google-cloud-compute`, `azure-mgmt-compute`, `hcloud`, `click` for the CLI, `rich` for terminal tables and `jinja2` for the HTML report.

## Usage

```bash
cloud-idle-report --provider aws --provider hcloud --min-idle-days 30 \
  --format html --out idle-report.html
```

## License

MIT

---

Archived on 2026-11-05. The idea moved to [aws-orphan-finder](https://github.com/moveeeax/aws-orphan-finder/issues/4).
