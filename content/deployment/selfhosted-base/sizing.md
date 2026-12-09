---
title: Sizing
description: Size Self-Hosted Base and its PostgreSQL database for the runs you start a second and the tasks you run at once.
icon: speedometer
weight: 10
variants: -flyte +union
---

# Sizing

Size Self-Hosted Base by how many runs you start a second: CPU runs out first. Memory stays within the container's limit, because Self-Hosted Base sets its Go memory limit to 90% of it. These numbers need Self-Hosted Base 2026.11.14 or later.

Measured in November 2026 on AWS, with Self-Hosted Base as one replica (CPU and memory requests equal to limits), PostgreSQL 16, and short tasks. Every run succeeded:

| | 1 CPU, 2 GiB | 2 CPUs, 4 GiB |
|---|---|---|
| Runs started a second, sustained | 128 with no errors. Accepted within 0.2 seconds at 32 a second, 0.5 seconds at 64, and 1.5 seconds at 128 (95th percentile) | 128 with no errors, accepted within 0.15 seconds (95th percentile) |
| Tasks running at once | 4,000 (as many as the test cluster held), with the task limit raised from its default of 500 | 4,000 (as many as the test cluster held), with the task limit raised from its default of 500 |
| What runs out first | CPU: Self-Hosted Base uses its full CPU from 64 runs a second | CPU: Self-Hosted Base nears its 2 CPUs at 128 runs a second |
| Self-Hosted Base memory at its busiest | 1.8 GiB, with about 13,000 actions in flight | 3.3 GiB |
| PostgreSQL at its busiest | 0.4 CPUs, 1.2 GiB, about 230 connections | 0.65 CPUs, 1.1 GiB, about 190 connections |

Each task adds about 10 KB to the database.

Self-Hosted Base runs at most 500 tasks at a time; the rest wait in the queue until one finishes. To run more at once, raise the limit to what your cluster can run:

```yaml
extraConfig:
  leaseworker:
    capacity: 4000
```

To accept runs quickly above about 32 a second, give Self-Hosted Base 2 CPUs. For thousands of tasks at once, also give it more database connections:

```yaml
resources:
  requests: {cpu: "2", memory: 4Gi}
  limits: {memory: 4Gi}
database:
  maxOpenConnections: 100
```

Give PostgreSQL 1 CPU and a connection limit of at least 300.
