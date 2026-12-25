# relay-job-orchestration-engine
A fault-tolerant job orchestration platform featuring concurrent workers, durable task queues, automatic retries, crash recovery, REST APIs, and a live monitoring dashboard. Benchmarked at 326 jobs/sec on synthetic I/O workloads.

# Relay
**A durable background job-processing platform**

Relay is a self-contained backend engineering project that demonstrates how asynchronous application workloads can be queued, processed concurrently, retried, and monitored without losing jobs when workers fail. The control plane includes a REST API and browser dashboard. Workers may run in separate processes sharing a local SQLite database.

No external Python dependencies are required to run the platform or backend test suite.

## Highlights

- **Durable transactional queue:** SQLite write-ahead logging, atomic claims, priority scheduling, delayed execution, and persisted results.
- **Concurrent workers:** configurable worker pool, plus independent worker processes on the same machine.
- **Fault recovery:** renewable job leases and unique fencing tokens; a dead worker's job is returned to the queue, and stale workers cannot commit a result.
- **Retry policy:** bounded exponential backoff, attempt limits, dead-letter jobs, replay with preserved history, and cancellation of queued jobs.
- **Idempotent submission:** a unique request key returns the existing job for an identical request and rejects conflicting reuse.
- **Observability:** live job counts, worker heartbeats, recent latency, completion activity, and an auditable event log.
- **Validation:** automated concurrency, persistence, API, and real process-crash tests; optional browser smoke test and GitHub Actions CI.

## Quick start (Windows / macOS / Linux)

Install Python 3.10 or newer. Extract the ZIP, open a terminal in the folder containing this README, then run:

```bash
python -m relay serve --workers 4
```

On Windows, use `py` instead of `python` if needed. Open **http://127.0.0.1:8080**. Select **Load demo workload** to enqueue 24 mixed-duration jobs. The demo intentionally includes recoverable failures and two jobs that exhaust their retry budgets. Inspect an individual job to see the payload, attempts, result, and transition history. Use the dead-letter filter to replay a job as a new job.

To experiment with an actual job, choose **New job**, select the SHA-256 task, and enter `{"text":"hello world"}`. The result contains its digest. To retry a transient failure, use `simulate` with `{"duration_ms":750,"fail_until":1}` and three attempts.

Press Ctrl+C to stop the server. Jobs and events persist in `relay_data/relay.db`.

### Separate API and worker processes

Run the following in two separate terminals from the project folder. Both processes use the same local database:

```bash
python -m relay --db relay_data/relay.db serve --workers 0
python -m relay --db relay_data/relay.db worker --count 4
```

You may start additional worker processes against that database. Stop a worker process while a long-running simulate job is executing to observe lease expiry and recovery by another live worker. A worker stopped gracefully finishes its current job; to demonstrate a crash, terminate its process forcibly (e.g., Task Manager on Windows). The lease defaults to four seconds.

### Optional container

```bash
docker build -t relay-local .
docker run --rm -p 127.0.0.1:8080:8080 -v relay-data:/app/relay_data relay-local
```

The Docker port binding intentionally exposes the unauthenticated development dashboard only on loopback.

## Architecture

```mermaid
flowchart LR
    C[Dashboard or API client] --> A[HTTP control plane]
    A --> Q[(SQLite WAL database)]
    W1[Worker process A] --> Q
    W2[Worker process B] --> Q
    Q --> E[Persisted transition history]
    E --> A
    Q --> R[Job leases and results]
    R --> A
```

The API validates requests and persists jobs plus audit events in a single transaction. Workers read a candidate and use `BEGIN IMMEDIATE` to serialize the claim transaction. Each claim receives a unique token and deadline. A heartbeat thread renews the active lease while the handler runs. Completion and failure require the current token and an unexpired lease. This guards database results against late writes from a superseded execution.

The database state machine is:

```mermaid
stateDiagram-v2
    [*] --> Queued: submit
    Queued --> Running: atomic claim
    Running --> Succeeded: valid result
    Running --> Queued: retry or expired lease
    Running --> Dead: attempt budget exhausted
    Queued --> Cancelled: cancel
    Dead --> [*]: replay creates a new job
```

Queued jobs never execute before their available time. Within the ready set, higher priority wins, followed by availability time and creation time. No job is deleted when replayed: the replacement has a new ID and links to the prior job.

## REST API

All mutations accept JSON with `Content-Type: application/json`. The application listens on 127.0.0.1 by default. The API is intentionally local and unauthenticated.

| Method | Route | Function |
|---|---|---|
| GET | `/api/health` | Server health |
| GET | `/api/stats` | Counters, active workers, recent p95 end-to-end latency |
| GET | `/api/jobs?state=queued&limit=50` | List jobs; state is optional |
| GET | `/api/jobs/{id}` | Job metadata, payload, and result |
| GET | `/api/events?job_id={id}` | Recent global or job-specific events |
| POST | `/api/jobs` | Enqueue a job |
| POST | `/api/jobs/{id}/cancel` | Cancel a queued job |
| POST | `/api/jobs/{id}/replay` | Replay a dead-letter job |
| POST | `/api/demo` | Enqueue the sample workload |

PowerShell example:

```powershell
$body = @{
    task = "sha256"
    payload = @{ text = "hello world" }
    priority = 2
    max_attempts = 3
    idempotency_key = "my-first-job"
} | ConvertTo-Json
Invoke-RestMethod -Uri http://127.0.0.1:8080/api/jobs -Method Post -ContentType "application/json" -Body $body
```

The same request with the same key returns HTTP 200 and the existing job. A new request returns 201. Reusing a key with a different request returns 409. The server validates priority, attempts, delay, task names, payload fields, and request size.

Supported handlers:

- `simulate`: simulated I/O duration in milliseconds (0–10,000) and configurable failed attempts.
- `sha256`: hash text, up to 50,000 characters.
- `summarize`: return count, mean, minimum, and maximum of 1–10,000 numeric values.

New handlers should be trusted code added to the task registry, with corresponding validation and idempotent side effects where needed.

## Verification

```bash
python -m unittest discover -s tests -v
```

The original build passed **18 automated tests**, including:
- simultaneous job claims from 12 threads;
- concurrent idempotent submissions;
- priority and delayed scheduling;
- retries, cancellation, and dead-letter replay;
- rejection of stale and forged fencing tokens;
- lease renewal on a long-running task;
- forcibly terminating an actual worker subprocess and recovering that job;
- transactional batch rollback, HTTP lifecycle, validation, and cross-origin rejection.

The test output is in `docs/test_results.txt`. The optional browser test and its execution status are described in `docs/browser_test_status.md`. CI is configured but has not been run on a hosted GitHub runner in the original development environment.

## Performance benchmark

```bash
python -m relay.benchmark --jobs 240 --duration-ms 20 --workers 1 4 8 --repeats 3
```

The benchmark queues 240 synthetic 20 ms I/O-like jobs in a clean local SQLite database per trial, starts the specified worker count, waits for terminal states, checks every job succeeded exactly once in those failure-free trials, and records elapsed time. Three trials were executed per configuration (2,160 total jobs). Median measured throughput in the original build environment:

| Workers | Median jobs/sec | Median elapsed for 240 jobs | Speedup vs 1 worker | Successful jobs across 3 trials |
|---:|---:|---:|---:|---:|
| 1 | 44.09 | 5.444 s | 1.00× | 720 / 720 |
| 4 | 169.55 | 1.415 s | 3.85× | 720 / 720 |
| 8 | 325.92 | 0.736 s | 7.39× | 720 / 720 |

Raw trials, platform metadata, and p95 end-to-end latency are saved in `docs/benchmark_results.json`. Your local results will vary. This is a synthetic I/O workload, not a production throughput guarantee or CPU-bound scaling benchmark.

## Engineering tradeoffs

- **Delivery semantics:** at least once until the attempt budget is exhausted, not exactly once. A crashed worker may have already performed an external effect; handlers must use their own idempotency keys for irreversible operations. Fencing protects database commits only.
- **Storage and topology:** SQLite WAL is appropriate for a local durable queue and a small number of processes. It has a single writer, and this project is not a multi-machine distributed queue. A production multi-host deployment could use PostgreSQL with skip-locked claims and server-managed time.
- **Leases:** a worker blocked beyond its lease can be replaced. A stale result is rejected; handlers must tolerate execution overlap. Wall-clock changes can affect lease deadlines.
- **Backpressure and retention:** no quotas, tenant isolation, or archival or purging policy yet. The audit log grows over time. A production implementation needs retention, admission control, and metrics export.
- **Security and exposure:** no authentication, RBAC, TLS, or production-grade HTTP server. Bind the service to loopback, keep payloads non-sensitive, and use an authenticated reverse proxy plus rate limiting before considering remote use.
- **Observability:** the dashboard polls every 1.5 seconds and charts rolling one-minute completion counts; it does not stream events. The p95 metric is the end-to-end time for the latest 100 successful jobs, including queuing and retries.

## Repository layout

```
relay/                 Python application
  store.py             Transactional queue and persistent state
  worker.py            Worker pool, leases, and execution
  tasks.py             Validated task handlers
  api.py               REST control plane and static dashboard
  benchmark.py         Reproducible throughput harness
  static/              HTML, CSS, and vanilla JavaScript dashboard
tests/                 Backend and optional browser tests
docs/                  Benchmark data and verification notes
.github/workflows/     CI configuration
Dockerfile             Optional local container
```

## Interview walkthrough

Be prepared to explain why the claim is atomic, what breaks if two workers read the same ready job, why lease tokens prevent stale result commits, and why retries are at-least-once rather than exactly-once. Demonstrate recovery by running two worker processes, submitting a long task, and terminating its original worker. Rerun the benchmark on your own machine and discuss how contention and workload type limit scaling.

After running and understanding this code and making your own changes, a concise résumé bullet could be:

> Built a durable job queue with crash recovery and REST APIs, achieving 326 jobs/s on synthetic I/O workloads.

Use the measured number from your own reproducible benchmark or clearly identify the supplied benchmark environment.
