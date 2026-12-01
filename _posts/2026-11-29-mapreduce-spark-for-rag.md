---
title: "Building a RAG Retrieval Pipeline with MapReduce, Spark, and TF-IDF"
date: 2026-11-29 18:00:00 +0200
categories: [CloudComputing, DistributedSystems]
tags: [MapReduce, Hadoop, Spark, TFIDF, RAG, BigQuery, CloudStorage, Workflows, GCP]
toc: true
math: true
---
# Phase 3 Distributed data processing: MapReduce & Spark for RAG

The goal is to prepare the retrieval corpus for the chat app two ways, classic MapReduce and Apache Spark, then land the result in Cloud Storage and BigQuery, and build a TF-IDF index that Phase 4's RAG step will query. 

## What I will build

Using MapReduce, I will implement a map, shuffle and reduce primitives, run them as a cloud job, with the pieces of Hadoop mapped onto GCP services (workers, HDFS / the shuffle, JobTracker and client). The using PySpark TF-IDF, I will implement two key RDD stages with flatMap / map / reduce ByKey and the provided code joints them into a table. Then, a colab notebook picks up the MapReduce result, runs the spark half printing the RDD lineage before the action and drawing tje job’s task timeline from Spark’s REST API afterwards, with the Spark UI. Then, writes the TF-IDF table to parquet, uploads it to Cloud Storage and loads it into BigQuery for retrieval queries. 

## Learning

### What is Hadoop?

**Apache Hadoop** is an open-source software framework designed to store and process massive datasets across clusters of standard, everyday computers instead of relying on a single expensive supercomputer. Hadoop is composed of 3 components.

**What are the 3 components?** 

- HDFS (Hadoop distributed file system). It’s the storage. It splits large files into fixed-size blocks and distributes them accross all machines in a cluster.
- YARN (yet another ressource nagoatiator). It’s the manager. It acts as the cluster’s traffic controller and resource manager. It tracks available CPU and RAM accross all machines and schedules which tasks run where. It tracks available CPU and RAM accross all machines and schedules which tasks run where.
- MapReduce

### **What is MapReduce?**

**MapReduce** is a distributed programming model and processing engine designed to process massive datasets across hundreds or thousands of commodity machines in parallel. Hadoop is the processing engine inside Hadoop that runs the computations. It solves a core engineering problem: how to split data across a massive cluster while automatically handling machine failures, network bottlenecks, and parallelization behind the scenes. 

> 
> 
> 
> <img width="386" height="259" alt="image" src="https://github.com/user-attachments/assets/c8ccdab1-4af3-4f6f-afe7-7e505f69d4d2" />
> 

Everything in MapReduce revolves around transforming data as **`(Key, Value)`** pairs through three distinct phases: 

1. Map: The framework splits input data into independent chunks (e.g., 64 MB or 128 MB blocks in HDFS) and assigns each chunk to a Mapper running on the same physical machine where the data lives (a principle called data locality). The developer writes a `map()` function that parses raw records and emits intermediate key-value pairs.
2. Shuffle: Handled automatically by the framework between Map and Reduce, this is the heaviest part of the job because data crosses the network. All intermediate pairs are sorted by key and partitioned so that every value sharing the same key lands on the exact same Reducer.
3. Reduce: Each Reducer receives a unique key alongside a list of all values associated with it, then runs the developer's `reduce()` function to merge them into a final output.

### What is Google Cloud Workflow? Why use it here?

It’s a serverless orchestration service that coordinates multiple API calls or Cloud Run functions in a defined order, written as a YAML state machine. Cloud Workflows computes Map and Reduce tasks simultaneously, enforces synchronization barriers between phases, and automatically recovers from crashes.

**Parallel + for**

Normally, a `for` loop in Workflows runs sequentially (one iteration after another). Adding **`parallel`** turns it into a concurrent **fan-out / fan-in** block:

```yaml
- run_mappers:
    parallel:
      for:
        value: split_id
        in: ${splits} # e.g., ["split_0", "split_1", "split_2"]
        steps:
          - call_mapper:
              call: http.post
              args:
                url: ${worker_url}
                body:
                  mode: "map"
                  split: ${split_id}
```

Workflows launches an HTTP request to the cloud Run worker for every split-id at the exact same time, this is fan-out. Fan-in automatically pauses at the end of the parallel block and waits until every single branch finishes before advancing to the next step. This guarantees no reducer starts reading shuffle partitions before all mappers have finished writing them to cloud storage. 

**Try / retry** 

To handle crashes without aborting the entire MapReduce job, wrapping the HTTP call in a try block with a retry policy

```yaml
- call_mapper:
    try:
      call: http.post
      args:
        url: ${worker_url}
        body: ...
    retry:
      predicate: ${http.default_retry_predicate}
      max_retries: 4
      backoff:
        initial_delay: 1
        max_delay: 10
        multiplier: 2
```

If a worker returns an HTTP 500/503 error, the try block catches the failure instead of crashing the workflow. 

#### What is Apache Spark?

Apache Spark is an in-memory distributed processing engine built to overcome Hadoop MapReduce's biggest bottleneck: writing data back to disk after every single step. 

One of the key function in Spark is RDD. An RDD is Spark's core abstraction, an immutable, distributed collection of objects split into partitions across multiple worker nodes (or CPU cores in your Colab runtime) so they can be processed in parallel.

All operation in RDD fall into two categories:

| **Concept** | **What it does** | **Examples in your TF-IDF lab** |
| --- | --- | --- |
| **Transformation** | Takes an RDD and defines a new RDD. Does not compute anything immediately. | `flatMap()`, `map()`, `reduceByKey()`, `join()` |
| **Action** | Triggers actual cluster computation and returns a value to your Python driver or writes to storage. | `collect()`, `count()`, `take()`, writing to Parquet |

#### What is Lazy evaluation?

When I write a chain of transformation in Python, spark does not touch any data yet, it records the recipe. Execution starts when I call an Action. This allows spark’s engine to inspect the entire pipeline, combineoperations, and minimize expensive data shuffles before running a single task. 

#### What is RDD lineage?

RDD lineage is the complete family tree of transformation that produced an RDD from its original input data. Because RDDs are immutable (cannot be changed in place) and evaluated lazily (nothing runs until an action is called), Spark does not store the actual intermediate data on disk. Instead, every time you call a transformation like `.flatMap()`, `.map()`, or `.reduceByKey()`, Spark records a pointer back to the parent RDD and the exact function applied to it.

### What is TF-IDF?

It stands for term frequency-inverse document frequency. It’s a numerical statistic used in search engines and RAG pipelines to measure how important a specific word is to one document relative to an entire collection of documents. Instead of simply counting words, which treats filler words like `"the"` or `"system"` as just as important as rare technical terms, TF-IDF rewards words that appear frequently in a specific document while penalizing words that appear everywhere across all documents. 

### What is Apache Parquet?

Apache Parquet is an open-source, binary column-oriented file format built for fast analytical queries and compact storage accross big data engines like Spark, BigQuery and DuckDB. The advantages with Parquet is column pruning, if a BigQuery retrieves query only inspects specific data, parquet lets the engine skip the unused column chunks on disk completely instead of reading and parsing entire rows. 

### What is Google BigQuery?

Google BigQuery is Google Cloud's serverless, petabyte-scale data warehouse. Instead of managing servers, clusters, or indexes, you load structured tables into BigQuery and query them using standard SQL.

#### How BigQuery works?

BigQuery stores tables in Google’s distributed storage layer and spins up thousands of parallel worker nodes on demand only when a SQL query runs. When loading a Parquet file from Cloud Storage into a native BigQuery table, BigQuery converts it into **Capacitor**, its internal columnar storage format. Like Parquet, Capacitor stores each column separately, compresses repeated values and skips irrelevant columns during queries. 

## Practice

### **Enable the APIs**

Let’s enable Cloud Storage, BigQuery, Cloud Run functions (`cloudfunctions`), Cloud Run, Cloud Build, Artifact Registry, Workflows, and Cloud Logging.

```yaml
gcloud services enable \
  storage.googleapis.com \
  bigquery.googleapis.com \
  cloudfunctions.googleapis.com \
  run.googleapis.com \
  cloudbuild.googleapis.com \
  artifactregistry.googleapis.com \
  workflows.googleapis.com \
  logging.googleapis.com
#output
Operation "operations/acat.p2-89248238899-52c07117-babe-4ddc-bc5f-ebb907472528" finished successfully.
```

### **Implement the MapReduce primitives and run the unit tests**

```python
def map_wc(text: str) -> list[tuple[str, int]]:
    """MAP: emit a ``(word, 1)`` pair for every token in one document."""
    # TODO: return a (word, 1) pair for each token in `text` (use tokenize()).
    return [(word, 1) for word in tokenize(text)]

def shuffle(pairs: list[tuple[str, int]]) -> dict[str, list[int]]:
    """SHUFFLE: group the mapped pairs by key → ``{word: [1, 1, ...]}``."""
    grouped: dict[str, list[int]] = {}
    for word, count in pairs: 
        grouped.setdefault(word, []).append(count)
    return grouped

def reduce_wc(grouped: dict[str, list[int]]) -> dict[str, int]:
    """REDUCE: sum each key's values → ``{word: count}``."""
    return {word: sum(values) for word, values in grouped.items()}
```

What is the `.setdefault()` ? 

`.setdefault(key, default)` is a Python dictionary method that looks up a key and, if the key does not exist yet, inserts it with a default value, all in a single step. It means that if key is already in the dictionary, it leaves the dict completely untouched and returns the existing value, if not, it inserts the key as default into the dict and returns default. It’s closed to `.get()` but get() doesn’t set the key as default if missing. 

#### How does workflow works?

They have 3 different functions, `main.py`, `workflow.yaml` and `run_mr.py` . 

```python
# main.py
"""Cloud Run function: one MapReduce *worker* (provided — no TODOs).

Hadoop runs your mapper and reducer inside worker processes on a cluster; here the same
role is played by a serverless function that Cloud Workflows invokes once per task. The
function is stateless — every task reads its input from Cloud Storage and writes its
output back there — so any invocation can run on any instance, and a failed task can
simply be run again (the outputs are overwritten, i.e. tasks are **idempotent**).

Two task types share one deployment, selected by the JSON body's ``task`` field:

``map``     {"task": "map", "bucket", "job", "split": i, "num_reducers": R}
    Reads ``<job>/input/split-<i>.json`` (a list of ``[doc_id, text]``), runs YOUR
    ``map_wc`` on every document, then *partitions* the emitted pairs by
    ``partition(word, R)`` and writes one file per reducer:
    ``<job>/shuffle/split-<i>/part-<r>.json``. That per-reducer split is the first half
    of the shuffle — Hadoop's mappers do exactly this on local disk.

``reduce``  {"task": "reduce", "bucket", "job", "partition": r, "num_splits": M}
    Reads its partition file from EVERY map task (``split-0..M-1/part-<r>.json``) — the
    second half of the shuffle, the "fetch" — concatenates the pairs, then runs YOUR
    ``shuffle`` (group by key) and ``reduce_wc`` (sum), writing ``<job>/output/part-<r>.json``.

Optional ``"chaos": p`` makes a task fail with HTTP 503 with probability ``p`` *before*
doing any work, to show that the job tracker (the workflow's retry policy) — not the
task — is responsible for fault tolerance. Deployed with ``gcloud functions deploy``
(see TASKS.md); run locally with ``python -m functions_framework --target=mr_worker``.
"""

from __future__ import annotations

import json
import random

import functions_framework
from flask import jsonify

from mapreduce import map_wc, partition, reduce_wc, shuffle

# --------------------------------------------------------------------------- #
# Cloud Storage access — tiny adapter so the unit tests can swap in a fake.
# --------------------------------------------------------------------------- #
def read_json(bucket: str, key: str):
    from google.cloud import storage

    blob = storage.Client().bucket(bucket).blob(key)
    return json.loads(blob.download_as_bytes().decode("utf-8"))

def write_json(bucket: str, key: str, obj) -> None:
    from google.cloud import storage

    blob = storage.Client().bucket(bucket).blob(key)
    blob.upload_from_string(json.dumps(obj), content_type="application/json")

# --------------------------------------------------------------------------- #
# The two task types
# --------------------------------------------------------------------------- #
def run_map(bucket: str, job: str, split: int, num_reducers: int) -> dict:
    docs = read_json(bucket, f"{job}/input/split-{split:03d}.json")

    # MAP: your map_wc, once per document in this split.
    pairs = [pair for _doc_id, text in docs for pair in map_wc(text)]

    # PARTITION: bucket the pairs by reducer, so each reducer can fetch just its share.
    by_reducer: list[list] = [[] for _ in range(num_reducers)]
    for word, one in pairs:
        by_reducer[partition(word, num_reducers)].append([word, one])
    for r, part in enumerate(by_reducer):
        write_json(bucket, f"{job}/shuffle/split-{split:03d}/part-{r}.json", part)

    return {"task": "map", "split": split, "docs": len(docs), "pairs": len(pairs)}

def run_reduce(bucket: str, job: str, part: int, num_splits: int) -> dict:
    # FETCH: this reducer's slice of every map task's output.
    pairs: list = []
    for split in range(num_splits):
        pairs.extend(tuple(p) for p in read_json(bucket, f"{job}/shuffle/split-{split:03d}/part-{part}.json"))

    # SHUFFLE (group by key) + REDUCE (sum): your code.
    counts = reduce_wc(shuffle(pairs))
    write_json(bucket, f"{job}/output/part-{part}.json", counts)

    return {"task": "reduce", "partition": part, "pairs_in": len(pairs), "keys_out": len(counts)}

def handle(body: dict) -> tuple[dict, int]:
    """Dispatch one task. Returns ``(response_json, http_status)``."""
    chaos = float(body.get("chaos") or 0)
    if chaos and random.random() < chaos:
        # 503 is what a crashed/overloaded worker looks like; the workflow retries it.
        return {"error": "simulated worker crash", "task": body.get("task")}, 503

    task = body.get("task")
    if task == "map":
        return run_map(body["bucket"], body["job"], int(body["split"]), int(body["num_reducers"])), 200
    if task == "reduce":
        return run_reduce(body["bucket"], body["job"], int(body["partition"]), int(body["num_splits"])), 200
    return {"error": f"unknown task {task!r}; expected 'map' or 'reduce'"}, 400

@functions_framework.http
def mr_worker(request):
    body = request.get_json(silent=True) or {}
    payload, status = handle(body)
    return jsonify(payload), status
```

`main.py` plays the role of the serverless worker. It exposes a single HTTP endpoint deployed as a Cloud Run function. Every time it receives a POST request, it inspects the JSON payload and executes one isolated slice of work. 

```yaml
# worflow.yaml
# Cloud Workflows definition: the MapReduce *job tracker* (provided — no TODOs).
#
# Hadoop's JobTracker (YARN's ApplicationMaster today) does three things: it fans map
# tasks out across the cluster, waits for all of them before starting the reducers
# (the barrier between the phases), and re-runs any task that fails. This workflow does
# exactly those three things, with Cloud Run function invocations as the tasks.
#
# Deploy:   gcloud workflows deploy mr-wordcount --source=phase-3-mapreduce-spark/workflow.yaml ...
# Run:      python phase-3-mapreduce-spark/run_mr.py ...   (see TASKS.md)
#
# Input (JSON):
#   worker_url    URL of your deployed mr-worker function
#   bucket        Cloud Storage bucket holding <job>/input/, receiving shuffle/ and output/
#   job           a per-run prefix, e.g. "mr-20260911-153000"
#   num_splits    number of map tasks (input splits)
#   num_reducers  number of reduce tasks (output partitions)
#   chaos         optional failure probability per task attempt (0 = none)
main:
  params: [args]
  steps:
    - init:
        assign:
          - worker_url: ${args.worker_url}
          - bucket: ${args.bucket}
          - job: ${args.job}
          - num_splits: ${int(args.num_splits)}
          - num_reducers: ${int(args.num_reducers)}
          - chaos: ${default(map.get(args, "chaos"), 0)}
          - map_results: []
          - reduce_results: []

    # ---- MAP PHASE: one task per input split, all running concurrently --------------- #
    # `parallel` + `for` = fan-out. `shared` lets every branch append to the same list.
    # `try`/`retry` is the fault tolerance: a task that answers 503 (or times out) is
    # simply invoked again, up to 5 times with exponential backoff. The task itself
    # knows nothing about this — which is why it must be idempotent.
    - map_phase:
        parallel:
          shared: [map_results]
          for:
            value: split
            range:
              - 0
              - ${num_splits - 1}
            steps:
              - call_map:
                  try:
                    call: http.post
                    args:
                      url: ${worker_url}
                      auth:
                        type: OIDC
                      timeout: 300
                      body:
                        task: map
                        bucket: ${bucket}
                        job: ${job}
                        split: ${split}
                        num_reducers: ${num_reducers}
                        chaos: ${chaos}
                    result: map_resp
                  retry:
                    predicate: ${http.default_retry_predicate}
                    max_retries: 5
                    backoff:
                      initial_delay: 1
                      max_delay: 10
                      multiplier: 2
              - record_map:
                  assign:
                    - map_results: ${list.concat(map_results, map_resp.body)}

    # ---- BARRIER: nothing below runs until every branch above has finished ----------- #
    # (That is just the semantics of a `parallel` step: it completes when all branches do.
    # In Hadoop this is the reason reducers cannot start summing until the last mapper
    # is done — a reducer's key may still be arriving from a straggler.)

    # ---- REDUCE PHASE: one task per output partition ----------------------------------- #
    - reduce_phase:
        parallel:
          shared: [reduce_results]
          for:
            value: part
            range:
              - 0
              - ${num_reducers - 1}
            steps:
              - call_reduce:
                  try:
                    call: http.post
                    args:
                      url: ${worker_url}
                      auth:
                        type: OIDC
                      timeout: 300
                      body:
                        task: reduce
                        bucket: ${bucket}
                        job: ${job}
                        partition: ${part}
                        num_splits: ${num_splits}
                        chaos: ${chaos}
                    result: reduce_resp
                  retry:
                    predicate: ${http.default_retry_predicate}
                    max_retries: 5
                    backoff:
                      initial_delay: 1
                      max_delay: 10
                      multiplier: 2
              - record_reduce:
                  assign:
                    - reduce_results: ${list.concat(reduce_results, reduce_resp.body)}

    - done:
        return:
          job: ${job}
          num_splits: ${num_splits}
          num_reducers: ${num_reducers}
          map_tasks: ${map_results}
          reduce_tasks: ${reduce_results}
```

`workflow.yaml` is the job tracker. It’s a declarative state machine that coordinates all worker invocations without keeping state inside the workers using parallel fan-out, sync barrier and fault tolerance. 

```yaml
# run_mr.py
#!/usr/bin/env python3
"""Drive one cloud MapReduce job and check it against the local reference (provided).

This is the Hadoop *client*: it does not compute anything itself. It

1. splits the corpus into ``num_splits`` input splits and uploads them to Cloud Storage
   (``gs://<bucket>/<job>/input/split-NNN.json``) — the HDFS "put";
2. starts an execution of your ``mr-wordcount`` workflow (the job tracker) and waits;
3. downloads the reducers' output partitions, merges them, and compares the result with
   ``mapreduce.word_count`` run locally — distributed == sequential is *the* correctness
   property of MapReduce;
4. publishes the merged counts as a public ``wordcount.json`` (what the grader reads) and
   writes ``submission/phase3_mapreduce.json``, which the Colab notebook folds into the
   final report.

Run it in Cloud Shell, after the function and the workflow are deployed (TASKS.md):

    python phase-3-mapreduce-spark/run_mr.py --project <PROJECT> --region <REGION> --worker-url <URL>

Add ``--chaos 0.3`` to make ~30% of task attempts fail, then watch the execution in the
console: the job still succeeds, because the workflow retries each failed task.
"""

from __future__ import annotations

import argparse
import json
import sys
import time
from datetime import datetime, timezone
from pathlib import Path

PHASE_DIR = Path(__file__).resolve().parent
REPO_ROOT = PHASE_DIR.parent
sys.path.insert(0, str(PHASE_DIR))

import corpus      # noqa: E402
import mapreduce   # noqa: E402
import report      # noqa: E402

OUT_PATH = REPO_ROOT / "submission" / "phase3_mapreduce.json"

# --------------------------------------------------------------------------- #
# Pure helpers (also unit-tested offline)
# --------------------------------------------------------------------------- #
def make_splits(documents: list[tuple[int, str]], num_splits: int) -> list[list[list]]:
    """Cut the corpus into ``num_splits`` contiguous input splits (JSON-friendly lists).

    A split is a *unit of work for one map task*, not one document — Hadoop's InputSplit
    holds many records for the same reason: per-task overhead is paid once per split.
    """
    if not 1 <= num_splits <= len(documents):
        raise ValueError(f"num_splits must be in 1..{len(documents)}, got {num_splits}")
    per = -(-len(documents) // num_splits)          # ceil division
    return [[[doc_id, text] for doc_id, text in documents[i:i + per]]
            for i in range(0, len(documents), per)]

def merge_outputs(parts: list[dict[str, int]]) -> dict[str, int]:
    """Concatenate the reducers' output partitions. Keys never overlap (see ``partition``)."""
    merged: dict[str, int] = {}
    for part in parts:
        for word, count in part.items():
            if word in merged:
                raise ValueError(f"word {word!r} appears in two partitions — partitioner bug")
            merged[word] = count
    return merged

# --------------------------------------------------------------------------- #
# Cloud side
# --------------------------------------------------------------------------- #
def ensure_public_bucket(client, name: str):
    """Get or create the bucket, and make its objects publicly readable (bucket IAM)."""
    try:
        bucket = client.get_bucket(name)
    except Exception:
        bucket = client.create_bucket(name, location="US")
        print(f"created bucket gs://{name}")
    policy = bucket.get_iam_policy(requested_policy_version=3)
    if not any("allUsers" in b["members"] and b["role"] == "roles/storage.objectViewer"
               for b in policy.bindings):
        policy.bindings.append({"role": "roles/storage.objectViewer", "members": {"allUsers"}})
        bucket.set_iam_policy(policy)
    return bucket

def run_workflow(project: str, region: str, workflow: str, args: dict, poll_s: float = 3.0) -> dict:
    """Start one execution and block until it finishes. Returns a plain-dict summary."""
    from google.cloud.workflows import executions_v1

    parent = f"projects/{project}/locations/{region}/workflows/{workflow}"
    client = executions_v1.ExecutionsClient()
    try:
        exe = client.create_execution(
            parent=parent,
            execution=executions_v1.Execution(argument=json.dumps(args)),
        )
    except Exception as exc:                       # surface the most common mistake clearly
        print(f"could not start workflow {parent}: {exc}", file=sys.stderr)
        print("Is it deployed in that region under that name? Try: gcloud workflows list",
              file=sys.stderr)
        raise SystemExit(2)
    exec_id = exe.name.rsplit("/", 1)[-1]
    print(f"execution started: {exe.name}")
    print(f"  watch it: https://console.cloud.google.com/workflows/workflow/{region}/{workflow}"
          f"/execution/{exec_id}?project={project}")

    while True:
        exe = client.get_execution(name=exe.name)
        if exe.state != executions_v1.Execution.State.ACTIVE:
            break
        time.sleep(poll_s)
    return {
        "name": exe.name,
        "state": exe.state.name,
        "result": json.loads(exe.result) if exe.result else None,
        "error": (exe.error.payload if exe.error and exe.error.payload else None),
    }

def main(argv=None) -> int:
    ap = argparse.ArgumentParser(description=__doc__.splitlines()[0])
    ap.add_argument("--project", required=True, help="your GCP project id")
    ap.add_argument("--region", required=True, help="region of the function AND the workflow")
    ap.add_argument("--worker-url", required=True, help="URL of the deployed mr-worker function")
    ap.add_argument("--workflow", default="mr-wordcount", help="workflow name (default: mr-wordcount)")
    ap.add_argument("--bucket", default=None, help="default: <project>-eurecomgpt")
    ap.add_argument("--num-splits", type=int, default=12, help="map tasks (default 12)")
    ap.add_argument("--num-reducers", type=int, default=4, help="reduce tasks (default 4)")
    ap.add_argument("--chaos", type=float, default=0.0, help="per-attempt failure probability")
    a = ap.parse_args(argv)
    bucket_name = a.bucket or f"{a.project}-eurecomgpt"

    from google.cloud import storage
    client = storage.Client(project=a.project)
    bucket = ensure_public_bucket(client, bucket_name)

    # 1. Split + upload -------------------------------------------------------------- #
    docs = corpus.load_documents()
    splits = make_splits(docs, a.num_splits)
    job = "mr-" + datetime.now(timezone.utc).strftime("%Y%m%d-%H%M%S")
    for i, split in enumerate(splits):
        bucket.blob(f"{job}/input/split-{i:03d}.json").upload_from_string(
            json.dumps(split), content_type="application/json")
    print(f"uploaded {len(splits)} input splits ({len(docs)} docs) to gs://{bucket_name}/{job}/input/")

    # 2. Run the job ------------------------------------------------------------------ #
    t0 = time.perf_counter()
    exe = run_workflow(a.project, a.region, a.workflow, {
        "worker_url": a.worker_url, "bucket": bucket_name, "job": job,
        "num_splits": len(splits), "num_reducers": a.num_reducers, "chaos": a.chaos,
    })
    cloud_s = time.perf_counter() - t0
    print(f"execution finished: {exe['state']} in {cloud_s:.1f}s")
    if exe["state"] != "SUCCEEDED":
        print("workflow failed:", json.dumps(exe["error"], indent=2)[:2000], file=sys.stderr)
        print("Open the console link above — the failing step and the worker's response are there.",
              file=sys.stderr)
        return 1

    # 3. Collect + verify ------------------------------------------------------------- #
    parts = [json.loads(bucket.blob(f"{job}/output/part-{r}.json").download_as_bytes())
             for r in range(a.num_reducers)]
    cloud_counts = merge_outputs(parts)

    t0 = time.perf_counter()
    local_counts = mapreduce.word_count(docs)
    local_s = time.perf_counter() - t0
    matches = cloud_counts == local_counts
    print(f"cloud job: {len(cloud_counts)} distinct words in {cloud_s:.1f}s  |  "
          f"local reference: {len(local_counts)} in {local_s*1000:.0f} ms  |  "
          f"identical: {matches}")
    if not matches:
        diff = {w for w in set(cloud_counts) | set(local_counts)
                if cloud_counts.get(w) != local_counts.get(w)}
        print(f"  {len(diff)} words differ, e.g. {sorted(diff)[:8]}", file=sys.stderr)

    # 4. Publish + record ------------------------------------------------------------- #
    bucket.blob("wordcount.json").upload_from_string(
        json.dumps(cloud_counts, sort_keys=True), content_type="application/json")
    public_url = f"https://storage.googleapis.com/{bucket_name}/wordcount.json"

    result = {
        "execution": exe["name"],
        "state": exe["state"],
        "job": job,
        "num_splits": len(splits),
        "num_reducers": a.num_reducers,
        "chaos": a.chaos,
        "map_tasks": exe["result"]["map_tasks"],
        "reduce_tasks": exe["result"]["reduce_tasks"],
        "cloud_elapsed_s": round(cloud_s, 1),
        "local_elapsed_s": round(local_s, 3),
        "vocab_size": len(cloud_counts),
        "top_terms": report.top_terms(cloud_counts, n=10),
        "wordcount_gcs_url": public_url,
        "matches_local": matches,
    }
    OUT_PATH.parent.mkdir(parents=True, exist_ok=True)
    OUT_PATH.write_text(json.dumps(result, indent=2), encoding="utf-8")
    print(f"public counts: {public_url}")
    print(f"wrote {OUT_PATH.relative_to(REPO_ROOT)} — commit it; the notebook reads it.")
    return 0 if matches else 1

if __name__ == "__main__":
    raise SystemExit(main())
```

`run_mr.py` is the Job driver. It runs from Cloud Shell terminal to submit, monitor, and validate the entire cloud job end-to-end. 

### **An identity for the job**

I create a dedicated Service Account (`mr-runner`) with only the two IAM permissions needed to run MapReduce pipeline, following the Principle of Least Privilege. Instead of running Cloud Workflows job and Cloud Run worker under GCP's default compute service account, I give both services a locked-down identity that can do two things and nothing else.

```bash
PROJECT_ID=$(gcloud config get-value project)
SA_EMAIL="mr-runner@${PROJECT_ID}.iam.gserviceaccount.com"

# 1. Create the service account
gcloud iam service-accounts create mr-runner \
  --display-name="MapReduce Job Runner"

# 2. Grant roles/run.invoker
gcloud projects add-iam-policy-binding "${PROJECT_ID}" \
  --member="serviceAccount:${SA_EMAIL}" \
  --role="roles/run.invoker"

# 3. Grant roles/storage.objectAdmin
gcloud projects add-iam-policy-binding "${PROJECT_ID}" \
  --member="serviceAccount:${SA_EMAIL}" \
  --role="roles/storage.objectAdmin"
```

**Why not just make the worker public?** 

If it were public, a random bot on the internet could spam your URL and fill up your storage (costing you money). By requiring the `mr-runner` badge, only Workflow is allowed to trigger the worker.

### **Deploy the worker function**

Deploy the 2nd-gen (Cloud Run) Python function named `mr-worker`, entry point `mr_worker`, deployed from source `phase-3-mapreduce-spark/`, running as `mr-runner`, in the same region as Phase 1 deployments (`us-central1`), I will reuse it for the workflow. It must not be publicly invokable, the flag added in Phase 1 is exactly the one to leave out. Use a timeout of 300s to ensure `mr-worker` can only run up to 5 minutes.

```bash
PROJECT_ID=$(gcloud config get-value project)

gcloud functions deploy mr-worker \
  --gen2 \
  --runtime=python311 \
  --region=us-central1 \
  --source=phase-3-mapreduce-spark/ \
  --entry-point=mr_worker \
  --trigger-http \
  --no-allow-unauthenticated \
  --service-account="mr-runner@${PROJECT_ID}.iam.gserviceaccount.com" \
  --timeout=300s
```

Let’s check the deployment and save the url: 

```bash
WORKER_URL=$(gcloud functions describe mr-worker \
  --gen2 \
  --region=us-central1 \
  --format="value(serviceConfig.uri)")

echo "$WORKER_URL"
#output
https://mr-worker-kpphvy3b6a-uc.a.run.app
```

I finally set up my two python functions into the mr_worker label and set the associated permissions and a specific URL because Cloud Workflows canno’t run local files but can only call a live cloud service with an HTTP URL. 

### **Deploy the workflow**

```bash
gcloud workflows deploy mr-wordcount 
	--location=$REGION \
  --source=phase-3-mapreduce-spark/workflow.yaml 
  --service-account=$SA
```

### **Run the job, watch it, break it**

```bash
PROJECT_ID="project-54f8e752-5266-4cfd-9ff"
REGION="us-central1"
WORKER_URL=$(gcloud functions describe mr-worker --gen2 --region="$REGION" --format="value(serviceConfig.uri)")

python phase-3-mapreduce-spark/run_mr.py \
  --project "$PROJECT_ID" \
  --region "$REGION" \
  --worker-url "$WORKER_URL"
#output
uploaded 12 input splits (60 docs) to gs://project-54f8e752-5266-4cfd-9ff-eurecomgpt/mr-20261129-155455/input/
execution started: projects/89248238899/locations/us-central1/workflows/mr-wordcount/executions/2bee1b3d-0e8a-4a00-8534-3b674ab5312d
  watch it: https://console.cloud.google.com/workflows/workflow/us-central1/mr-wordcount/execution/2bee1b3d-0e8a-4a00-8534-3b674ab5312d?project=project-54f8e7
52-5266-4cfd-9ff
execution finished: SUCCEEDED in 10.8s
cloud job: 2221 distinct words in 10.8s  |  local reference: 2221 in 9 ms  |  identical: True
public counts: https://storage.googleapis.com/project-54f8e752-5266-4cfd-9ff-eurecomgpt/wordcount.json
```

**Summary**

I built a Word Count job that counted words across the entire corpus combined (`{"marcius": 89}`). It tells which words are common overall, but it cannot tell which document is most relevant to a search query.

### **Implement the Spark stages**

Let’s implement the TF-IDF, which scores how important a word is to a specific document. 

```python
def term_freq(docs_rdd):
    """TF stage. Input RDD of ``(doc_id, text)``; return RDD of ``((term, doc_id), tf)``.

    Emit a ``((term, doc_id), 1)`` for every token (use ``tokenize``), then sum per key.
    """
    # TODO: flatMap each (doc_id, text) to ((term, doc_id), 1) pairs via tokenize(text),
    #       then reduceByKey to sum the counts.
```

Writing in spark style means shifting from imperative Python to functional pipelines (chaining small functions onto a distributed collection, an RDD). In Spark, data is split across multiple worker nodes, it’s not possible to write a `for` loop over an RDD. Instead, it passes a mini-function (`lambda`) into Spark, and Spark ships that mini-function out to wherever the data partitions live.

- `rdd.map(lambda item: new_item)` changes the shape of each element without changing how many elements are in: turn (value, text) into (value, len(text)) for example.
- `rdd.flatMap(lambda item: [ ... for ... ])`turns one document (value1, value2) into 2 separetes items: value1 and value2.
- `.reduceByKey(lambda a, b: a + b)` groups alll items with the exact same `key` and repeatedly applies the 2 arg function until one single value remains for that key.

### **Open the notebook in Colab**

Let’s check the performance benchmark comparing the distributed cloud MapReduce execution against a single process local python baseline using the same function. 

```python
MR_PATH = 'submission/phase3_mapreduce.json'
try:
    mr_cloud = json.load(open(MR_PATH))
except FileNotFoundError:
    raise SystemExit(f'{MR_PATH} not found in your clone — run run_mr.py in Cloud Shell '
                     '(TASKS.md Task 6), commit the file, push, and re-run section 0.')

# Local reference: same primitives, one process, no network.
t0 = time.perf_counter()
counts = mapreduce.word_count(docs)
local_s = time.perf_counter() - t0
top = report.top_terms(counts, n=10)

print(f"cloud job : {mr_cloud['num_splits']} map tasks, {mr_cloud['num_reducers']} reduce tasks, "
      f"{mr_cloud['cloud_elapsed_s']} s, state {mr_cloud['state']}")
print(f'local run : {local_s*1000:.0f} ms')
print('vocab size:', len(counts), '| top terms:', top)
assert [list(x) for x in mr_cloud['top_terms']] == top, 'MapReduce result mismatch: cloud vs local'
print('OK: cloud job and local reference agree on the top terms')
#output
cloud job : 12 map tasks, 4 reduce tasks, 26.6 s, state SUCCEEDED
local run : 27 ms
vocab size: 2221 | top terms: [['your', 126], ['have', 102], ['him', 95], ['my', 95], ['marcius', 89], ['his', 86], ['our', 74], ['menenius', 67], ['all', 66], ['their', 66]]
OK: cloud job and local reference agree on the top terms
```

The output shows local takes 27ms while Cloud takes 26.6. Even though local word-counting math still only took 27ms total, I paid distributed coordination overhead across 16 seperate remote tasks. 

Now, let’s see with PySpark. I build the lineage: 

```python
docs_rdd = spark.sparkContext.parallelize(docs)              # distributes the list; no computation
tfidf_rdd = spark_tfidf.build_tfidf_rdd(docs_rdd, len(docs))  # your term_freq + doc_freq, join, map -> rows

# Nothing has run yet. This is the recorded lineage: RDD -> parent RDD -> ... -> source.
print(tfidf_rdd.toDebugString().decode())
#output
(4) PythonRDD[16] at RDD at PythonRDD.scala:57 []
 |  MapPartitionsRDD[15] at mapPartitions at PythonRDD.scala:169 []
 |  ShuffledRDD[14] at partitionBy at NativeMethodAccessorImpl.java:0 []
 +-(4) PairwiseRDD[13] at join at /content/repo/phase-3-mapreduce-spark/spark_tfidf.py:56 []
    |  PythonRDD[12] at join at /content/repo/phase-3-mapreduce-spark/spark_tfidf.py:56 []
    |  UnionRDD[11] at union at NativeMethodAccessorImpl.java:0 []
    |  PythonRDD[9] at RDD at PythonRDD.scala:57 []
    |  MapPartitionsRDD[4] at mapPartitions at PythonRDD.scala:169 []
    |  ShuffledRDD[3] at partitionBy at NativeMethodAccessorImpl.java:0 []
    +-(2) PairwiseRDD[2] at reduceByKey at /content/repo/phase-3-mapreduce-spark/spark_tfidf.py:32 []
       |  PythonRDD[1] at reduceByKey at /content/repo/phase-3-mapreduce-spark/spark_tfidf.py:32 []
       |  ParallelCollectionRDD[0] at readRDDFromFile at PythonRDD.scala:298 []
    |  PythonRDD[10] at RDD at PythonRDD.scala:57 []
    |  MapPartitionsRDD[8] at mapPartitions at PythonRDD.scala:169 []
    |  ShuffledRDD[7] at partitionBy at NativeMethodAccessorImpl.java:0 []
    +-(2) PairwiseRDD[6] at reduceByKey at /content/repo/phase-3-mapreduce-spark/spark_tfidf.py:44 []
       |  PythonRDD[5] at reduceByKey at /content/repo/phase-3-mapreduce-spark/spark_tfidf.py:44 []
       |  MapPartitionsRDD[4] at mapPartitions at PythonRDD.scala:169 []
       |  ShuffledRDD[3] at partitionBy at NativeMethodAccessorImpl.java:0 []
       +-(2) PairwiseRDD[2] at reduceByKey at /content/repo/phase-3-mapreduce-spark/spark_tfidf.py:32 []
          |  PythonRDD[1] at reduceByKey at /content/repo/phase-3-mapreduce-spark/spark_tfidf.py:32 []
          |  ParallelCollectionRDD[0] at readRDDFromFile at PythonRDD.scala:298 []
# and then run it 
t0 = time.perf_counter()
rows = tfidf_rdd.collect()        # ACTION: everything above executes now
spark_s = time.perf_counter() - t0
print(f'tf-idf rows: {len(rows)} in {spark_s:.1f} s'); print(rows[:3])
#output
tf-idf rows: 5975 in 3.8 s
[{'term': 'citizen', 'doc_id': 0, 'tf': 6, 'df': 14, 'idf': 1.455287232606842, 'tfidf': 8.731723395641051}, {'term': 'citizen', 'doc_id': 2, 'tf': 3, 'df': 14, 'idf': 1.455287232606842, 'tfidf': 4.365861697820526}, {'term': 'citizen', 'doc_id': 4, 'tf': 4, 'df': 14, 'idf': 1.455287232606842, 'tfidf': 5.821148930427368}]
```

It finally runs in 3.8 seconds, which is faster than cloud MapReduce, but slower than local python. 

```python
import requests
from datetime import datetime
import matplotlib.pyplot as plt
from matplotlib.patches import Patch

# Spark's UI and its REST API live on the driver (localhost:4040 unless that port was taken).
api = spark.sparkContext.uiWebUrl + '/api/v1/applications/' + spark.sparkContext.applicationId

# The most recent job is the collect() above; a job = one action.
job = max(requests.get(api + '/jobs').json(), key=lambda j: j['jobId'])
stages = sorted((s for s in requests.get(api + '/stages').json()
                 if s['stageId'] in job['stageIds'] and s['status'] == 'COMPLETE'),
                key=lambda s: s['stageId'])

print(f"job {job['jobId']}: {len(stages)} stages, {job['numTasks']} tasks")
print(f"{'stage':>5}  {'tasks':>5}  {'shuffle write':>13}  {'shuffle read':>12}  name")
for s in stages:
    print(f"{s['stageId']:>5}  {s['numTasks']:>5}  {s['shuffleWriteBytes']/1024:>10.1f} KB"
          f"  {s['shuffleReadBytes']/1024:>9.1f} KB  {s['name']}")

# One bar per task: launch time and duration come from the stage's task list.
parse = lambda ts: datetime.strptime(ts, '%Y-%m-%dT%H:%M:%S.%fGMT')
bars = []                                              # (stage, launch_dt, duration_s)
for s in stages:
    tasks = requests.get(f"{api}/stages/{s['stageId']}/{s['attemptId']}/taskList?length=1000").json()
    bars += [(s['stageId'], parse(t['launchTime']), t['duration'] / 1000) for t in tasks]
t_zero = min(b[1] for b in bars)
bars.sort(key=lambda b: (b[0], b[1]))

colors = plt.cm.tab10.colors
fig, ax = plt.subplots(figsize=(10, 0.3 * len(bars) + 1.5))
for y, (stage, launch, dur) in enumerate(bars):
    ax.barh(y, dur, left=(launch - t_zero).total_seconds(), color=colors[stage % 10])
ax.set_xlabel('seconds since first task launched'); ax.set_ylabel('task')
ax.set_title('Spark task timeline for the TF-IDF job (one bar = one task)')
ax.legend(handles=[Patch(color=colors[st % 10], label=f'stage {st}')
                   for st in sorted({b[0] for b in bars})], loc='lower right')
ax.grid(axis='x', alpha=0.3); plt.show()
#output
job 0: 4 stages, 12 tasks
stage  tasks  shuffle write  shuffle read  name
    0      2        51.0 KB        0.0 KB  reduceByKey at /content/repo/phase-3-mapreduce-spark/spark_tfidf.py:32
    1      2        23.7 KB       51.0 KB  reduceByKey at /content/repo/phase-3-mapreduce-spark/spark_tfidf.py:44
    2      4        65.4 KB       74.7 KB  join at /content/repo/phase-3-mapreduce-spark/spark_tfidf.py:56
    3      4         0.0 KB       65.4 KB  collect at /tmp/ipykernel_5480/3212155679.py:2

```

<img width="841" height="478" alt="image 1" src="https://github.com/user-attachments/assets/cde2705e-5d87-436a-bfbb-ff9e1f2fb60c" />


The stage 0 is the slowest (around 2s) because it’s during this step includes cold-start from python workers. 

**Result**

| **Execution Engine** | **Workload** | **Wall Time** | **Primary Bottleneck** |
| --- | --- | --- | --- |
| **Single-Process Python** | Global Word Count | **27 ms** | Pure in-memory dictionary lookups; zero serialization or network I/O |
| **Local PySpark (2 vCPUs)** | Full TF-IDF (3 shuffles) | **3.8 s** | JVM/Python worker startup (~2 s) and `PythonRDD` serialization |
| **Cloud MapReduce (Clean)** | Global Word Count (16 tasks) | **10.8 s** | HTTP round trips, OIDC auth, and 48 GCS shuffle object writes/reads |
| **Cloud MapReduce (Chaos 0.3)** | Global Word Count + Retries | **26.6 s** | Exponential backoff delays and re-executed HTTP `503` worker calls |

### Closing the Loop

Rather than keeping TF-IDF scores trapped in notebook, I exported rows to Apache Parquet and uploaded the file to Google Cloud Storage. From there, BigQuery ingested the file via a server-side load job, inferring the schema diretly from the Parquet without passing rows through the notebook. Querying  the resulting table surfaces terms (voices, belly, citizen) instead of stopwords. 

```python
from google.cloud import bigquery
bq = bigquery.Client(project=PROJECT)
DATASET = f'{PROJECT}.eurecomgpt'
bq.create_dataset(bigquery.Dataset(DATASET), exists_ok=True)
TABLE = f'{DATASET}.tfidf'

# Server-side load: BigQuery reads the Parquet from GCS itself.
job = bq.load_table_from_uri(
    f'gs://{BUCKET}/tfidf.parquet', TABLE,
    job_config=bigquery.LoadJobConfig(source_format=bigquery.SourceFormat.PARQUET,
                                      write_disposition='WRITE_TRUNCATE'))
job.result()   # blocks until the load finishes

q = f'SELECT term, doc_id, tfidf FROM `{TABLE}` ORDER BY tfidf DESC LIMIT 10'
top_by_tfidf = [[r.term, r.doc_id, round(r.tfidf, 4)] for r in bq.query(q).result()]
print('top by tf-idf:', top_by_tfidf)
#output
top by tf-idf: [['voices', 56, 17.9176], ['receive', 5, 16.3774], ['belly', 4, 14.9787], ['voices', 59, 14.3341], ['condition', 31, 13.6048], ['letter', 37, 13.6048], ['citizen', 1, 13.0976], ['lamb', 33, 12.283], ['officer', 44, 11.9829], ['enough', 35, 11.9829]]
```

## Source

1. https://research.google/pubs/mapreduce-simplified-data-processing-on-large-clusters/
2. https://hadoop.apache.org/docs/stable/hadoop-mapreduce-client/hadoop-mapreduce-client-core/MapReduceTutorial.html
3. http://youtube.com/watch?v=lg1TFM3HFAk
4. https://www.youtube.com/watch?v=purrLTWn178
5. https://www.youtube.com/watch?v=wNRjR6Cds5s&list=PL2IsFZBGM_IHCl9zhRVC1EXTomkEp_1zm
6. https://www.youtube.com/watch?v=5L0oyrwiNNE
7. https://www.youtube.com/watch?v=x1u5TotQ0G0
8. https://www.youtube.com/watch?v=KLFadWdomyI
9. https://www.youtube.com/watch?v=CFw4peH2UwU
10. https://www.youtube.com/watch?v=_iEizIC_5yo
