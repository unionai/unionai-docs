---
title: Union On-Demand Compute
description: Run tasks on GPUs and CPUs that Union.ai provisions, operates, and bills by the minute, by sending runs to the union-ondemand queue.
icon: gpu-card
weight: 6
variants: -flyte +union
---

# Union On-Demand Compute

> [!NOTE] Early access
> Union On-Demand Compute is in early access. [Request access or share your GPU capacity needs](https://union.ai/on-demand?utm_source=docs#request-access)
> to get the queue enabled for your organization.

Union On-Demand Compute gives your runs GPUs and CPUs that Union.ai provisions, operates, and bills by the
minute. There is no cluster to run and no capacity commitment. Send a run to the `union-ondemand`
queue:

```bash
flyte run --queue union-ondemand my_workflow.py main
```

Union.ai finds the capacity, builds and starts your image, and tears everything down when the run
ends. The run appears in your project like any other run, with queue depth, metrics, progress,
errors, and the image build.

## When to use it

During early access, use Union On-Demand Compute for work that is not business-critical and does not involve
sensitive IP or data. For critical, IP-sensitive, or data-sensitive workloads, use your own data
plane (Union-Managed or Self-Managed).

| Your situation | Use |
|---|---|
| Short, on-demand GPU jobs: evaluations, fine-tuning, batch inference, backfills | Union On-Demand Compute |
| Overflow beyond your own clusters, or waiting on cloud quota | Union On-Demand Compute, alongside your own data plane |
| You want GPUs without signing a capacity contract first | Union On-Demand Compute |
| Steady GPU usage, committed monthly spend, or dedicated single-tenant nodes | [Share your capacity needs](https://union.ai/on-demand?utm_source=docs#request-access) or contact your account team. Union.ai is scoping committed pool usage and dedicated capacity based on demand. |
| Workloads that must stay inside your own cloud account or require SOC 2 / HIPAA today | Union-Managed or Self-Managed |

## How it fits with other Union deployments

Union On-Demand Compute runs inside your existing Union organization. During early access, enable it alongside a **Union-Managed** or **Self-Managed** data plane in the same control plane for pay-as-you-go or overflow batch workloads.

When used alongside your own clusters:

- Runs sent to `union-ondemand` execute entirely on Union-operated compute and read/write to the object store bucket configured for Union On-Demand Compute.
- Runs sent to your own queues stay completely inside your cloud account and VPC.
- A single run cannot span `union-ondemand` and another queue.

| | Union On-Demand Compute | Union-Managed | Self-Managed |
|---|---|---|---|
| **Who operates compute** | Union.ai | Union.ai in your cloud account | You (any Kubernetes) |
| **Machine isolation** | Shared machines, gVisor sandbox per task | Dedicated to your organization | Dedicated to your organization |
| **Where data lives** | Object store bucket you own | Your cloud account and VPC | Your cloud or on-prem environment |
| **Secrets and logs** | Stored by Union.ai. See [Data security](#data-security). | In your data plane | In your data plane |
| **Workloads supported** | Batch tasks (single-node up to 8 GPUs) | Batch, multi-node, Apps, serving, volumes | Batch, multi-node, Apps, serving, volumes |
| **Setup** | Connect a bucket in the console | Automated Union setup in your cloud | Helm install on your Kubernetes cluster |
| **Compliance (current)** | Early access (not covered by SOC 2 or HIPAA BAA) | Union enterprise security and compliance | Union control plane + your data plane controls |

## How it works

Union On-Demand Compute is backed by the `union-ondemand` queue, which your control plane schedules onto like any other
[queue](./queues). Union.ai operates the compute behind it. The data your tasks read and write
lives in a bucket you own.

1. **You send a run to the queue** from the CLI, the Python SDK, or the launch form in the UI.
2. **Union.ai builds the image.** The remote image builder builds the image for your run and stores
   it privately for your organization.
3. **The control plane schedules each task.** Union.ai finds capacity for the CPUs, memory, and
   GPUs the task requests.
4. **Each task starts in its own sandbox.** It reads its inputs from your bucket, writes its
   outputs back, and reports progress to your control plane.
5. **The sandbox is removed when the task ends**, along with its scratch disk.

### Concepts

| Concept | What it means on Union On-Demand Compute |
|---|---|
| Queue | `union-ondemand` appears in your organization's queue list once enabled. The queue page shows runs and actions completed per day and the CPU, memory, and GPU minutes used. |
| Whole runs | An entire run executes on Union On-Demand Compute. A run that starts on `union-ondemand` keeps all its child actions there, and a run on one of your own queues cannot place children on it. Inside a run on `union-ondemand`, CPU and GPU tasks can call each other. |
| Your bucket | One object store bucket you own holds run metadata (inputs, outputs, run context, reports) and raw data (files, directories, dataframes). If Union.ai cannot reach your bucket, runs fail with a retryable error. They are never served from storage that Union.ai owns. |
| Images | Built by the remote image builder. Local image builds are not supported. |
| Sandboxed tasks | Every task, CPU or GPU, runs in a gVisor sandbox. CPU tasks run as Kubernetes pods in a namespace used only by your organization. GPU tasks run as sandboxed containers on the GPU provider's machines. |
| Capacity | Best effort, sourced across providers at request time. There is no uptime commitment. |

## Prerequisites

- Early access enabled for your organization ([request access](https://union.ai/on-demand?utm_source=docs#request-access)).
- An organization admin who can manage clusters and secrets.
- An S3-compatible bucket you own, and an access key scoped to it. Use a bucket that only Union
  On-Demand Compute uses.
- `flyte` 2.15.1 or later. `get_logs` returns logs for GPU tasks from 2.13.6. Versions before 2.15.1 upload
  local `File` and `Dir` inputs to storage the queue can't read, and rebuild the image on every run.

> [!WARNING] Egress charges
> Union On-Demand Compute may run in a different cloud or region from your bucket. If your storage
> provider charges egress, it bills you for every read from Union On-Demand Compute. Cloudflare R2 and
> Tigris do not charge egress fees.

## Enable the queue

Enable the queue once per organization.

1. In the console, open **Settings → Queues** and find the **Union On-Demand** section.
2. Select **Enable** and enter your storage details:

   | Field | Value |
   |---|---|
   | Bucket | The exact bucket name |
   | Endpoint | Empty for Amazon S3. For R2, `https://<account>.r2.cloudflarestorage.com`, where `<account>` is your Cloudflare account ID |
   | Region | The bucket's region. For R2, `auto` |
   | Access key ID and secret access key | The key you created for this bucket |

3. Union.ai validates the store by writing, reading back, and deleting a test object. Only public
   HTTPS endpoints are accepted. The secret access key is stored as a managed secret and is never
   shown again.

The `union-ondemand` queue appears in your queue list, usually within seconds and within 10 minutes
at most.

## Run on Union On-Demand Compute

Set the queue on the run context:

```python
import flyte

env = flyte.TaskEnvironment(
    name="gpu",
    resources=flyte.Resources(gpu="RTX_PRO_6000:1"),
)


@env.task
async def main() -> str:
    return "Hello from Union On-Demand Compute"


if __name__ == "__main__":
    flyte.init_from_config()
    run = flyte.with_runcontext(queue="union-ondemand").run(main)
    print(run.url)
```

You can also set `queue="union-ondemand"` on a `flyte.TaskEnvironment` or a task, or make it the
default queue for an organization, domain, or project in **Default Settings**. See
[Queues](../tasks/task-configuration/queues) for every way to target a queue.

Build images with the remote image builder (`image_builder="remote"`).

In the launch form, **Queue override** on the **Settings** tab offers `union-ondemand` alongside your
active queues, whatever the project's default queue is, if you have the permissions
[Launch deployed tasks from the UI](../tasks/task-deployment/launch-from-ui#choose-a-queue) lists. Union.ai still
checks the run when you submit it and refuses a task that the queue doesn't support (see [Limits](#limits)).
If the task sets its own queue, pick that queue or leave the override empty.

### Watch the run

Follow the run in your project as usual. A GPU task shows **Looking for GPU** while capacity is
found, then **GPU container started**. The queue page's **Overview** tab shows runs and actions
completed and the CPU, memory, and GPU minutes they used over the last 6 hours, 24 hours, or 7 days.

## Change storage, rotate keys, or disable

- **Edit storage or rotate keys** from the same **Union On-Demand** section: select **Edit settings**,
  then **Edit storage** on the **Storage** tab. Keep the old key valid until runs that started before
  the rotation finish.
- **Moving to a different bucket** leaves earlier outputs and cache entries behind, so a cache hit
  on an earlier output fails.
- **Disable** removes the queue from your organization and deletes your storage settings. To
  re-enable, enter the storage details and the access key again. Disabling does not wait for runs that are in flight. Let them finish, or abort them,
  before you disable.

## Billing

For rates, contact your Union.ai account team.

- **Per minute, while your action runs.** Billing starts when the action starts running and stops
  when it ends.
- **No charge for start-up, idle time, or teardown.** Provisioning machines, pulling images, and
  shutting down are not billed.
- **Billed on what you request or use, whichever is higher.** Tasks are billed for the vCPUs and
  memory they request or use while running; GPU tasks are billed for GPU time along with their
  vCPU and memory.
- **Image builds are billed as vCPU time.** A build is billed for its build time multiplied by the
  builder's 16 vCPUs, at the vCPU rate.
- **Local disk included.** Each action gets up to 200 GB of scratch disk at no extra charge.
- **Your object store, your bill.** Your storage provider charges you for storage and egress.
- **No minimum spend.**

The `union-ondemand` queue page shows CPU, memory, and GPU minutes for completed work. Charges
appear on your Union.ai invoice.

## Limits

Union On-Demand Compute runs batch work only.

| Supported | Not supported |
|---|---|
| Batch work: training, fine-tuning, evaluations, batch inference, backfills | Apps and online model serving (on the shared pool) |
| CPU-only and GPU tasks, and runs that mix them | Mixing Union On-Demand Compute and your own queues in one run |
| Up to 8 GPUs of one type in a task (for example, an 8×H100 task gets up to 64 vCPUs and 320 GiB of memory) | Multi-node or interconnected GPU jobs on the shared pool (Ray, Spark, MPI, InfiniBand) |
| Images from the remote image builder | Local image builds |
| On-demand GPU capacity | GPU tasks marked `interruptible`, which fail at scheduling |
| Data through your bucket, plus scratch space that is removed when the task ends | Persistent volumes |
| | Named pod templates, and pod settings that reach outside the task: host paths and host namespaces, node selectors, tolerations, init containers, security contexts, service accounts, and secret volumes |
| | Sidecars or other extra containers in GPU tasks, which run a single container |
| | Reusable containers |
| | Confidential computing and machines dedicated to one customer |

Need online serving, Union Apps, or multi-node distributed training on Union-operated compute? [Share your requirements](https://union.ai/on-demand?utm_source=docs#request-access). Union.ai is expanding capacity and scoping reserved and dedicated options for these workloads.

### Capacity and regions

- **Available GPU types:** In early access, the queue accepts tasks that request NVIDIA T4, L4,
  L40S, RTX PRO 6000, or H100. If you need H200, B200, or committed/dedicated capacity,
  [share your requirements](https://union.ai/on-demand?utm_source=docs#request-access).
- Capacity is best effort, with no SLA or guarantee on GPU availability during early access. A task
  that cannot be placed waits in the queue until capacity is free. If a GPU task's sandbox gets no
  GPU within about 20 minutes, the attempt fails with `CreateSandboxFailed` and is retried as a
  system failure. If you need guaranteed capacity,
  contact your Union.ai account team to scope committed or dedicated options.
- The number of GPUs of each type running at once is capped across all organizations.
- A GPU task runs until its timeout, or for 24 hours if it sets none.
- CPU tasks run in AWS US East (Ohio), `us-east-2`. GPU tasks run wherever the GPU provider has
  capacity, in a cloud and region it chooses (including outside the US, such as Europe or Asia).
  Region pinning is not available today.

### What is kept after a task ends

Nothing is kept on the machine. The task's sandbox and scratch space are torn down when the task
ends, and its outputs are in your bucket. Logs of a finished run stay available in Union.ai for 90
days.

## Security model

Union On-Demand Compute is multi-tenant. Machines are shared between customers, and every task, CPU or
GPU, is isolated in its own gVisor sandbox that is removed when the task ends. Your data is stored in
a bucket you own, never in Union-owned storage, and is processed on machines Union.ai operates while
your tasks run. Union.ai operates the service and holds the access keys you provide.

If your security policy requires machines that no other customer uses, run on your own data plane
(Union-Managed or Self-Managed). The rest of the platform works the same way there.

### Data security

Union On-Demand Compute is the exception to the [Zero Trust](../../security/_index) guarantees that
cover your own data planes. Union.ai runs the compute, and it stores your organization's secrets
and your tasks' logs:

| What | Where it is | Who holds it |
|---|---|---|
| Task inputs, outputs, files, directories, dataframes, and reports | Your bucket | You |
| Your tasks' code and data while they run | Machines that Union.ai operates, shared with other customers | Union.ai |
| Container images | Built and stored privately for your organization | Union.ai |
| The bucket's access keys, and the secrets your tasks use | Encrypted, in Union.ai's control plane, and passed to your tasks | Union.ai |
| Task logs | Union.ai's infrastructure | Union.ai |
| Run records: names, status, timings, errors | Your control plane, as for any run | Union.ai |

Traffic between your tasks and your bucket travels over TLS on networks that Union.ai and its
infrastructure providers operate, not through your own network.

### Isolation from other customers

Machines are not dedicated to a customer, and one machine may run tasks for several customers at
once. Isolation comes from the sandbox each task runs in.

- **Its own kernel boundary.** Each task runs on gVisor (the `runsc` runtime), a user-space kernel
  that handles the task's system calls itself. Your code never talks directly to the host's kernel.
  A kernel vulnerability or container escape inside one sandbox does not give access to the machine
  or to other sandboxes.
- **Its own filesystem and processes.** A task sees only its image and its own scratch disk. It
  cannot see processes or files that belong to other tasks or to the host.
- **Short-lived.** A sandbox exists only while your task runs.
- **Network.** Tasks do not accept connections from other customers' tasks. Outbound internet
  access is open, so tasks can reach your bucket and your control plane, install packages, and
  download models. If you need outbound access restricted to an allowlist, contact your Union.ai
  account team.

Pod settings that reach outside the task are refused. If a task is rejected with
`violates PodSecurity baseline`, remove the host access or added privileges it asks for. The
[Limits](#limits) table lists the refused settings.

### Your data

Run data is written to an object store bucket you own:

- **Metadata:** inputs, outputs, run context, and reports.
- **Raw data:** files, directories, and dataframes.

A run on Union On-Demand Compute always uses your configured bucket and path. Union.ai does not copy your
data into storage it owns. Run records in your control plane (names, status, timings, errors) are
kept as they are for any run.

Data travels between your tasks and your bucket over TLS. You and your storage provider control
encryption at rest in your bucket.

### Your bucket and access keys

To read and write your bucket, Union On-Demand Compute needs access keys that you create and give to
Union.ai.

- **Use a separate bucket.** Use a bucket that only Union On-Demand Compute uses, with keys scoped to that
  bucket alone. Keep data that runs on Union On-Demand Compute should not touch in a different bucket.
- **Keys are validated.** Union.ai checks that the keys can read, write, and delete a test object
  before it enables the queue. Only HTTPS endpoints are accepted.
- **Keys are encrypted at rest.** Union.ai stores them encrypted with AES-256-GCM, bound to your
  organization, with the encryption key held in a cloud secret manager separate from the database.
  No API, UI, or notification returns them. Viewers of your settings see only the bucket and
  endpoint.
- **Keys are available to your tasks.** The keys are passed to your tasks as standard environment
  variables, so your code and libraries such as `boto3` and `s3fs` can use your bucket directly.
  Any code you run on Union On-Demand Compute, including third-party packages, can use them.
- **Rotation.** You can rotate the keys at any time. Tasks that start after the rotation receive
  the new keys.

### How tasks talk to your control plane

Tasks report progress, start child actions, and read run metadata by calling your control plane.
They authenticate with credentials that Union.ai manages for your organization's use of Union
On-Demand Compute. These credentials are never shown to you or to anyone outside Union.ai's services, and
they act only within your organization.

### What you are trusting Union.ai with

Running your code on compute that Union.ai operates means trusting Union.ai as the operator.

- **Union.ai and its infrastructure providers run the machines.** The providers host the hardware
  and the sandbox runtime. They are bound by contract to Union.ai's security requirements and are
  named on the Union.ai subprocessor list.
- **A small number of Union.ai engineers can administer the service.** They need this access to
  run and repair it. The access requires single sign-on with multi-factor authentication and is
  logged.
- **Union.ai holds your storage keys.** They are encrypted at rest, and no API or UI returns them.
  Union.ai's services decrypt them only to pass them to your tasks, where the engineers who
  administer the service could read them.
- **Confidential computing is not offered.** Your code and data are processed in normal memory. If
  you need hardware-encrypted memory, customer-held keys, or machines no other customer uses, run
  on your own data plane.

### Who can access your tasks

gVisor protects the machine and other customers from your code. It does not hide a task from
whoever operates the machine the task runs on. A person with root on a machine can enter a sandbox
and read the task's memory and scratch disk. Without root on that machine, the sandbox cannot be
entered.

| Who | What they can reach | How it is limited |
|---|---|---|
| Other customers | Nothing. | Each task runs in its own gVisor sandbox, in a namespace used only by your organization, with network isolation between organizations. |
| People in your organization | Your runs, logs, and results. | The roles and permissions you set in Union.ai. |
| Union.ai staff who do not administer the service | No access to the machines or to running tasks. | Access is granted only to the engineers who run the service. |
| Union.ai engineers who administer the service | A running task's settings, including the secrets and storage keys passed to it, and its logs. With root on a machine, they can enter a task's sandbox and read its memory and scratch disk. | A small group. Access requires single sign-on with multi-factor authentication and is logged. Entering a sandbox requires root on the machine. |
| Infrastructure providers | The machines they host. GPU tasks run on a provider's machines and in the provider's gVisor runtime, so the provider's operators hold machine-level access there. | Bound by contract to Union.ai's security requirements and named on the Union.ai subprocessor list. |

### Compliance

During early access, Union On-Demand Compute is not covered by Union.ai's SOC 2 report, HIPAA commitments, or
business associate agreements (BAAs). Do not run regulated data or protected health information on
Union On-Demand Compute. Use Union-Managed or Self-Managed for regulated workloads today; expanded
compliance and region controls for Union On-Demand Compute are on the Union.ai roadmap.

### Shared responsibility

| Area | Responsible |
|---|---|
| Machines, operating systems, GPU drivers, and the sandbox runtime | Union.ai |
| Isolation between customers | Union.ai |
| Building and storing your images | Union.ai |
| Encrypting your storage keys and passing them only to your tasks | Union.ai |
| The bucket, its access policy, its encryption, and its egress charges | You |
| Creating, scoping, and rotating the access keys you give Union.ai | You |
| The code and dependencies you run | You |
| Who in your organization can launch runs on Union On-Demand Compute | You |

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `PermissionDenied` when enabling | Your user cannot manage clusters, or cannot manage secrets when you enter a key. Ask an organization admin. |
| `AccessDenied` or `NoSuchBucket` during validation | The key or bucket name is wrong, or the key lacks read, write, or delete on the bucket. |
| `endpoint "<x>" is not https` or `endpoint "<x>" is not a public host` | Private and internal endpoints are refused. Use a public HTTPS endpoint. |
| Runs fail with `the organization's object store is unavailable` | Union.ai cannot reach your bucket with the stored key. Check the key and bucket, then retry. |
| A GPU attempt fails with `CreateSandboxFailed` | No GPU of that type was found in time. The attempt is retried. |
| `accelerator "<x>" is not available on this queue` | Union On-Demand Compute does not offer that GPU type. Use one of the [available GPU types](#capacity-and-regions). |
| Task rejected with `violates PodSecurity "baseline:latest"` | The task asks for host access or added privileges, which Union On-Demand Compute does not allow. |

## Related pages

- [Request access or share GPU capacity needs](https://union.ai/on-demand?utm_source=docs#request-access)
- [Queues](../tasks/task-configuration/queues): target a queue from task code.
- [Managing queues](./queues): create and manage your own queues.
- [Container images](../tasks/task-configuration/container-images): build images with the remote
  image builder.
