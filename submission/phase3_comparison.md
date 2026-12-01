# Phase 3 — Comparison Writeup

Copy this file to `submission/phase3_comparison.md`, fill in every answer slot, and commit it:

```bash
cp phase-3-mapreduce-spark/comparison_template.md submission/phase3_comparison.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**, they are how the
grader finds your answers. Anything you write outside the markers is ignored, so add extra
prose, tables or images freely.

Numbers in section 1 must **match `submission/phase3_report.json`** — copy them across, do not
retype from memory; they are checked against it.

---

## 1. Facts from your runs

Numbers only (e.g. `12`, `20.3`, `0.041`).

| | Value |
|---|---|
| Map tasks in the cloud job (`mapreduce.num_splits`) | <!--answer:num_map_tasks-->12<!--/answer--> |
| Reduce tasks in the cloud job (`mapreduce.num_reducers`) | <!--answer:num_reduce_tasks-->4<!--/answer--> |
| Cloud MapReduce wall time, seconds (`mapreduce.cloud_elapsed_s`) | <!--answer:cloud_elapsed_s-->26.6<!--/answer--> |
| Local single-process wall time, seconds (`mapreduce.local_elapsed_s`) | <!--answer:local_elapsed_s-->0.017<!--/answer--> |
| Spark wall time for the `collect`, seconds (`tfidf.spark_elapsed_s`) | <!--answer:spark_elapsed_s-->4.0<!--/answer--> |
| Number of **stages** in the Spark job (read off notebook 2b / 3a) | <!--answer:num_stages-->4<!--/answer--> |
| Task **retries** you counted in your `--chaos` run (0 if none happened) | <!--answer:chaos_retries-->7<!--/answer--> |

**Explain the timings.** The three wall times above cover the same 60 documents, but not the
same job: the single-process run and the cloud MapReduce are *the same word count*; Spark's
time is for *TF-IDF*, which is more work (two `reduceByKey`s and a `join`). Rank the three and
explain what each is spending its time on. Say which comparison is like-for-like, and what the
Spark number — a heavier job, on one machine — tells you about where the cloud job's time goes.
(~80 words)

<!--answer:timing_explanation-->
From fastest to slowest: local single-process Python (0.01 s), local PySpark (3.8 s), and cloud MapReduce (26.6 s). The like-for-like comparison is local Python versus cloud MapReduce, since both compute the exact same word count; local Python runs in RAM with zero network or serialization cost, whereas cloud MapReduce spends almost all its time on Workflows orchestration, OIDC auth, 16+ HTTPS Cloud Run calls, chaos retries, and 48 GCS shuffle file writes/reads. Although Spark executes a heavier multi-shuffle TF-IDF pipeline, keeping intermediate shuffles in local memory/disk makes it ~7× faster than cloud MapReduce, proving that the cloud job's latency comes from remote RPC and object-storage I/O rather than computation.
<!--/answer-->

**What the counts tell you.** From your stage count: how many shuffles did the Spark job have,
and which operations in `spark_tfidf.py` caused them? From your retry count: roughly what
fraction of the 16 task attempts was retried, and is that what `--chaos 0.3` should produce?
(~50 words)

<!--answer:counts_interpretation-->
Four stages correspond to 4 − 1 = 3 shuffle boundaries, caused by reduceByKey in term_freq, reduceByKey in doc_freq, and join in build_tfidf_rdd. With 7 retries across 16 logical tasks (23 total attempts), roughly 30% of attempts failed and retried (7/23 ≈ 0.30, or ~44% extra retries relative to 16 tasks), matching the theoretical expectation p / (1 - p) = 0.3 / 0.7 ≈ 0.43 for --chaos 0.3.
<!--/answer-->

---

## 2. Spark: transformations, actions, lineage

**Transformations vs actions.** Go through `spark_tfidf.py` and the notebook's Spark cells.
Name each RDD operation and say whether it is a transformation or an action. What happened
when you ran `build_tfidf_rdd` — and what happened when you ran `collect`? (~60 words)

<!--answer:transformations_vs_actions-->
In spark_tfidf.py and the notebook, parallelize, flatMap, reduceByKey (in term_freq and doc_freq), map (in doc_freq and build_tfidf_rdd), and join are lazy transformations, while collect is an eager action. Calling build_tfidf_rdd executed no computation and returned immediately after recording the logical DAG lineage (toDebugString()). Calling collect() materialized that DAG into a 4-stage physical job and gathered all 5,975 rows back to the driver.
<!--/answer-->

**Lineage and recovery.** Using the lineage you printed in 2b and the timeline in 3a: if the
worker holding one output partition of the *first* `reduceByKey` died, what would Spark have
to recompute, and what could it reuse? Name the stage or shuffle boundary where the recovery
starts. (~50 words)

<!--answer:lineage_recovery-->
Spark would reuse the surviving output partition of Stage 1 (ShuffledRDD[3], the first reduceByKey) and the unchanged source ParallelCollectionRDD[0] in memory. Recovery starts at Stage 0 (ParallelCollectionRDD[0] → flatMap → shuffle map write before the ShuffledRDD[3] boundary), recomputing only the map records needed to rebuild that single missing partition of ShuffledRDD[3] before re-running downstream Stage 2 and Stage 3 tasks that depend on it.
<!--/answer-->

---

## 3. Your cloud MapReduce, mapped onto Hadoop

Name the GCP service or file that played each role (one line each):

- **JobTracker** (schedules tasks, waits for the map phase, retries failures):
  <!--answer:role_jobtracker-->Acts as the master coordinator that manages the job lifecycle, assigns tasks to nodes near the data, and restarts failed tasks.<!--/answer-->
- **Workers** (run your map and reduce code):
  <!--answer:role_workers-->Execute the map and reduce functions on assigned data splits, writing intermediate results to local disk and final results to HDFS<!--/answer-->
- **HDFS** (holds inputs, shuffle files, outputs):
  <!--answer:role_hdfs-->Serves as the distributed storage layer that splits input data into blocks across nodes and stores the final replicated output<!--/answer-->
- **Partitioner** (decides which reducer owns a key):
  <!--answer:role_partitioner-->Routes intermediate key-value pairs to specific reducers so that all values for the same key end up together<!--/answer-->

**The barrier.** There is no explicit "wait for all mappers" step in `workflow.yaml`. Where,
exactly, is the barrier between the map and reduce phases — which construct provides it?
(~30 words)

<!--answer:barrier_location-->
The parallel: block wrapping the for loop in map_phase inside workflow.yaml acts as an implicit fork-join barrier: Cloud Workflows blocks until every parallel mapper branch completes before advancing to reduce_phase.
<!--/answer-->

**Idempotence.** The workflow retries a task that failed. Why is that safe with the worker as
written, and what would go wrong if `run_map` *appended* its pairs to the shuffle file instead
of overwriting it? (~60 words)

<!--answer:idempotence-->
Each mapper writes deterministically to a fixed GCS object path keyed by (job_id, split_id, reducer_id) and overwrites the entire file on completion. Because run_map is idempotent, retrying a task that failed after writing to GCS produces the exact same shuffle file. If run_map appended instead, any retry after a partial or post-write failure would duplicate that split's tokens in the shuffle file, inflating the final word counts.
<!--/answer-->

**The chaos run.** What did you see in the execution log and in Logs Explorer when you ran
with `--chaos 0.3`? Did the job still succeed, and was the final answer still identical to the
local reference? (~50 words)

<!--answer:chaos_observations-->
In Logs Explorer and the workflow execution logs, roughly 30% of worker HTTP requests failed with injected HTTP 503 errors, triggering Cloud Workflows' retry policy and increasing wall time to 26.6 s. Despite the transient failures, the execution finished with state: SUCCEEDED and matches_local: true, producing final word counts identical to the local reference.
<!--/answer-->
