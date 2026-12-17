---
title: Online forecasting API
icon: lightning-charge
description: Serve Timestral as an autoscaling FastAPI app that batches concurrent requests into shared forward passes.
weight: 2
variants: +flyte +union
mermaid: true
---

# Online forecasting API

> [!NOTE]
> Code available [on GitHub](https://github.com/unionai/unionai-examples/tree/main/v2/tutorials/timestral). See [Time series models](../_index) for setup, the container image, and model loading.

This tutorial serves Timestral over HTTP as a Flyte app. A client posts a history and a horizon, and gets back the median and the quantiles it asked for. The app:

- loads the checkpoint once per replica, before the replica takes traffic,
- coalesces concurrent requests into batched forward passes with `DynamicBatcher`,
- keeps one replica warm and adds replicas as requests pile up, and
- can serve whichever checkpoint the latest [batch forecasting](../batch-forecasting/_index) run picked.

```mermaid
flowchart LR
    C1[client] --> A
    C2[client] --> A
    C3[client] --> A
    subgraph R["replica (1 to 4) · CPU"]
      A["POST /forecast"] --> Q[DynamicBatcher]
      Q -- "one forward pass<br/>per batch" --> M[Timestral]
    end
    P[(latest batch_forecasting run)] -. "champion model id" .-> R
```

## Deploy it

Serve a fixed checkpoint:

```bash
python forecast_api.py --model mistralai/Timestral-28M
```

Or serve the checkpoint the latest batch forecasting run picked:

```bash
python forecast_api.py --champion
```

The command prints the app URL. Open `<app-url>/docs` for the interactive OpenAPI page.

## Request and response

A request carries the history, oldest first, with `null` for missing values. It can add known-future and past-only covariates. Quantile levels must be among Timestral's 21 levels.

{{< code file="/unionai-examples/v2/tutorials/timestral/forecast_api.py" fragment=schema lang=python >}}

```bash
curl -X POST <app-url>/forecast -H 'content-type: application/json' \
  -d '{"values": [12.1, 13.4, null, 15.0, 14.2, 13.9, 15.8, 16.1], "horizon": 4, "quantiles": [0.05, 0.95]}'
```

```json
{
  "model": "mistralai/Timestral-28M",
  "horizon": 4,
  "median": [15.8622, 15.5827, 15.4699, 15.4071],
  "quantiles": {
    "0.05": [12.5678, 11.6371, 10.858, 10.2948],
    "0.95": [18.5677, 19.5193, 20.8784, 22.1719]
  }
}
```

## Batch concurrent requests

One request is one series, but a batched forward pass is much cheaper per series: on a laptop CPU, Timestral-28M forecasts 64 series of 1,024 steps about 5 times faster in one batch than one at a time. `DynamicBatcher` starts a batch with the first waiting request, adds requests that arrive in the next 10 ms, up to 64, and hands them to `_process` as one batch. Each caller awaits a future for its own result.

{{< code file="/unionai-examples/v2/tutorials/timestral/forecast_api.py" fragment=batching lang=python >}}

Histories differ in length, so `_process` left-pads the shorter ones with NaN. Timestral reads NaN as missing, so the padding doesn't change the forecast. Requests with covariates have their own shapes and go straight to the model. That path checks each covariate row's length, allows at most 16 rows, and trims the history to `MAX_CONTEXT` like the batched path. A lock keeps forward passes one at a time, because PyTorch already uses every CPU the replica requests.

## The app

FastAPI's `lifespan` hook loads the checkpoint and starts the batcher before the replica reports ready. A new replica doesn't receive requests until the model is in memory.

{{< code file="/unionai-examples/v2/tutorials/timestral/forecast_api.py" fragment=fastapi_app lang=python >}}

`FastAPIAppEnvironment` serves the app. The checkpoint comes in through a parameter, exposed to the process as the `TIMESTRAL_MODEL` environment variable.

{{< code file="/unionai-examples/v2/tutorials/timestral/forecast_api.py" fragment=app_env lang=python >}}

`flyte.app.Scaling` sets the replica policy:

| Setting | Value | Effect |
| --- | --- | --- |
| `replicas` | `(1, 4)` | One replica is always warm, so the first request never waits for a cold start. Up to four serve a spike. |
| `metric` | `Scaling.Concurrency(val=32)` | The autoscaler targets 70% of this value, about 22 requests in flight per replica, and adds replicas when the average rises above that. |
| `scaledown_after` | `300` | Extra replicas are removed after five idle minutes. |

If a replica crashes, the platform replaces it, and the others keep serving in the meantime.

> [!WARNING] Public endpoint
> The example sets `requires_auth=False` so you can call it with `curl` and `forecast_client.py`. That deploys a public, unauthenticated endpoint: anyone with the URL can send requests and scale the app up to four replicas. Beyond a demo, remove that line to require a {{< key product_name >}} token on every request.

## Test it without deploying

`smoke_test` runs the service once as a task, through both the batched and the covariate paths, without deploying the app. It runs in the app's image, so it needs nothing beyond the setup install:

```bash
flyte run forecast_api.py smoke_test
```

To run it on your machine instead, with `--local`, first install PyTorch and Timestral, pinned to the same commit as the image:

```bash
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install "timestral @ git+https://github.com/mistralai/timestral.git@a534bdbd244d64f3d9d743f46c7bf6fc330ed4ff"
flyte run --local forecast_api.py smoke_test
```

## Serve the champion from the pipeline

`--champion` swaps the literal model ID for a `flyte.app.RunOutput`. At deploy time, it resolves to the first output of the latest successful run of `forecast_pipeline`, the champion's Hugging Face repo ID. If no run of the pipeline has succeeded, the deploy fails.

{{< code file="/unionai-examples/v2/tutorials/timestral/forecast_api.py" fragment=deploy lang=python >}}

Re-run the batch pipeline when new data arrives, then redeploy with `--champion`. The API serves whichever checkpoint scored best on the latest data.

## Load-test it

`forecast_client.py` sends concurrent requests with synthetic hourly histories of different lengths and reports throughput and latency:

{{< code file="/unionai-examples/v2/tutorials/timestral/forecast_client.py" fragment=client lang=python >}}

```bash
python forecast_client.py <app-url> --requests 500
```

Throughput depends on the checkpoint, the history lengths, and the replica's CPUs. Larger checkpoints and longer histories cost more per forecast, so size `resources` and `Scaling` for the checkpoint you serve. Keep more than about 22 requests per replica in flight and the app adds replicas, which you can watch in the UI.
