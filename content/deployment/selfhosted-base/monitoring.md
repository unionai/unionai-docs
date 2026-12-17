---
title: Monitoring
description: Collect Self-Hosted Base's own metrics with Prometheus, load starter alerts, and import a health dashboard into Grafana.
icon: heart-pulse
weight: 8
variants: -flyte +union
---

# Monitoring

Self-Hosted Base serves Prometheus metrics about itself: its API, its task scheduler, and its connection to the database. Collect them to get an alert when Self-Hosted Base is down or unhealthy, and a dashboard that shows where to look first. This page sets that up with three files:

| File | What it does |
|---|---|
| {{< download "/_static/public/selfhosted-base/podmonitor.yaml" "podmonitor.yaml" >}} | Tells Prometheus to scrape Self-Hosted Base |
| {{< download "/_static/public/selfhosted-base/prometheus-rules.yaml" "prometheus-rules.yaml" >}} | Eight alerts, listed in [Alerts](#alerts) |
| {{< download "/_static/public/selfhosted-base/selfhosted-base-dashboard.json" "selfhosted-base-dashboard.json" >}} | A Grafana dashboard, **Union Self-Hosted Base — Health** |

This page covers the health of the Self-Hosted Base platform itself. To follow your runs, tasks, and their resource use, use the observability built into Union.ai, such as a task's **Metrics** tab ([task metrics](./metrics)) and its logs.

The examples on this page assume Self-Hosted Base is installed in the `union` namespace. If you used another namespace, replace `union` in the commands and in the files.

## Install Prometheus and Grafana

The files need the Prometheus Operator, Grafana, and kube-state-metrics, and Prometheus must scrape cAdvisor. The `kube-prometheus-stack` chart installs and configures all of them, with Alertmanager to send the alerts. If you already run it, skip to [Scrape Self-Hosted Base](#scrape-self-hosted-base).

```bash
helm install kube-prometheus-stack kube-prometheus-stack \
  --repo https://prometheus-community.github.io/helm-charts \
  --version 94.5.0 -n monitoring --create-namespace
```

To route alerts to Slack, PagerDuty, or email, configure Alertmanager through the chart's `alertmanager.config` value.

To show task metrics from the same Prometheus, point `metrics.prometheusURL` at `http://kube-prometheus-stack-prometheus.monitoring.svc:9090`; see [Bring your own Prometheus](./metrics#bring-your-own-prometheus).

## Scrape Self-Hosted Base

Self-Hosted Base serves its metrics on its `metrics` port, `10254`, at `/metrics`. Check that they're there:

```bash
kubectl -n union port-forward deploy/selfhosted-base 10254:10254
```

In another terminal:

```bash
curl -s localhost:10254/metrics | grep '^leasor:workers_connected'
```

```text
leasor:workers_connected 1
```

The Deployment is named after your Helm release: the release name itself if it contains `selfhosted-base`, otherwise `<release>-selfhosted-base`. `kubectl -n union get deploy` lists it.

Then apply the PodMonitor:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PodMonitor
metadata:
  name: union-selfhosted-base
  namespace: union
  labels:
    release: kube-prometheus-stack
spec:
  namespaceSelector:
    matchNames:
      - union
  selector:
    matchExpressions:
      - key: app.kubernetes.io/name
        operator: In
        values: [selfhosted-base, onebox]
  podMetricsEndpoints:
    - port: metrics
      path: /metrics
      interval: 30s
      scrapeTimeout: 10s
```

```bash
kubectl apply -f podmonitor.yaml
```

- **`release` label:** `kube-prometheus-stack` only picks up PodMonitors and rules labeled with its own release name. If you installed it under another name, change the label to match.
- **Selector:** it matches the Self-Hosted Base pod whatever your release is called. `onebox` is the chart's former name, for installs made from it. The node agent and the bundled database and bucket aren't scraped.
- **Why a PodMonitor:** port `10254` isn't on the Self-Hosted Base Service, so a ServiceMonitor can't reach it. The chart's NetworkPolicy already allows it.

Within a minute, Prometheus scrapes the pod. To check, port-forward Prometheus and query `up{container="onebox"}`:

```bash
kubectl -n monitoring port-forward svc/kube-prometheus-stack-prometheus 9090:9090
```

```bash
curl -s 'localhost:9090/api/v1/query' --data-urlencode 'query=up{container="onebox"}' \
  | jq -r '.data.result[].value[1]'
```

It prints `1`. `onebox` is the name of the Self-Hosted Base server container in every install. The UI's container is `console`.

## Load the alerts

Download {{< download "/_static/public/selfhosted-base/prometheus-rules.yaml" "prometheus-rules.yaml" >}}. If you installed Self-Hosted Base in another namespace, or `kube-prometheus-stack` under another release name, edit them in the file. Then apply it:

```bash
kubectl apply -f prometheus-rules.yaml
```

Prometheus loads the rules within about a minute. They appear under **Alerts** in the Prometheus UI.

### Alerts

| Alert | Severity | Fires when |
|---|---|---|
| `SelfHostedBaseDown` | critical | Prometheus hasn't scraped Self-Hosted Base for 2 minutes. It runs as one replica, so the UI, the API, and task scheduling are all unavailable. |
| `SelfHostedBaseRestarting` | warning | The server container restarted twice or more in 15 minutes. |
| `SelfHostedBaseOOMKilled` | critical | The server or UI container was killed for exceeding its memory limit in the last 15 minutes. |
| `SelfHostedBaseHighMemory` | warning | The server container stays above 85% of its memory limit for 10 minutes. |
| `SelfHostedBaseAPIErrors` | warning | More than 5% of API requests fail with a server error for 5 minutes. |
| `SelfHostedBaseNoWorker` | critical | No task worker has been connected for 2 minutes, so no task can start. |
| `SelfHostedBaseTasksNotStarting` | warning | Tasks are waiting and none has started for 10 minutes. |
| `SelfHostedBaseTaskFailures` | warning | Three or more pods in the namespace can't start (for example `ImagePullBackOff`), or tasks are retried for system errors. |

Each alert's description says what to check first.

## Import the dashboard

1. Port-forward Grafana:

   ```bash
   kubectl -n monitoring port-forward svc/kube-prometheus-stack-grafana 3000:80
   ```

   In another terminal, get the `admin` password:

   ```bash
   kubectl -n monitoring get secret -l app.kubernetes.io/component=admin-secret \
     -o jsonpath='{.items[0].data.admin-password}' | base64 --decode
   ```

2. Open `http://localhost:3000`, then **Dashboards → New → Import**.
3. Upload {{< download "/_static/public/selfhosted-base/selfhosted-base-dashboard.json" "selfhosted-base-dashboard.json" >}} and click **Import**. If your Prometheus isn't Grafana's default data source, select it in the dashboard's **Datasource** list.
4. If you installed Self-Hosted Base in another namespace, set the dashboard's **Namespace** field to it.

The dashboard has four rows:

| Row | Panels |
|---|---|
| Status at a glance | Whether the server is scraped, connected workers, restarts in the last hour, active runs, memory use against the limit, and the API's server error rate |
| API health | Requests by status code, the RPCs failing most often, and latency (50th, 95th, and 99th percentile) |
| Workflow and task execution | Tasks by scheduling state, actions finishing by phase, task pods by phase, and retries |
| Resources and database | Memory and CPU of the server and UI containers, and the latency and errors of the scheduler's database calls |

## Use another monitoring stack

Any collector that reads Prometheus metrics can scrape Self-Hosted Base. Give it the pod's `metrics` port (`10254`) and path `/metrics`, and keep the `namespace` and `container` labels: the alerts and the dashboard filter on them. The pod alerts also need kube-state-metrics and cAdvisor.

The rules file is a Prometheus Operator resource. For a Prometheus that reads rule files, extract the rule groups:

```bash
yq '.spec' prometheus-rules.yaml > selfhosted-base-rules.yaml
```

The dashboard works with any Grafana that has a Prometheus data source.

Self-Hosted Base doesn't monitor your PostgreSQL database or your bucket. Use your provider's metrics for those, for example Amazon CloudWatch for RDS and S3.

## Gotchas

| Symptom | Cause and fix |
|---|---|
| `SelfHostedBaseRestarting` fires right after you install with `bundled.enabled: true` | Self-Hosted Base starts before the bundled PostgreSQL accepts connections, and restarts until it does. The alert clears within 15 minutes. |
| `SelfHostedBaseDown` fires, but the pod is running | Prometheus isn't scraping it. Check that the PodMonitor's `release` label matches your Prometheus's `podMonitorSelector` (`kubectl get prometheus -A -o yaml \| grep -A2 podMonitorSelector`), and that its namespaces match your install. |
| The rules don't appear in Prometheus | The PrometheusRule's `release` label doesn't match your Prometheus's `ruleSelector`. |
| **Action completions by terminal phase**, the retries series in **Task pods and retries**, and **Database call latency (p95) and errors** show **No data** | These series appear after the first task runs. |
