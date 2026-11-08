# Phase 2 — Reflection: where does parallelism stop helping?

Copy this file to `submission/phase2_reflection.md`, fill in every answer slot, and commit it:

```bash
cp phase-2-tiny-gpt/reflection_template.md submission/phase2_reflection.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**, they are how the
grader finds your answers. Anything you write outside the markers is ignored, so add extra
prose, tables or your threading plot freely.

Numbers in section 1 must **match `submission/phase2_report.json`** — copy them across, do not
retype from memory; they are checked against it.

---

## 1. Your measurements

| | Value |
|---|---|
| Naive attention, ms (`attention.naive_ms`) | <!--answer:attn_naive_ms-->229.70 ms<!--/answer--> |
| Vectorized attention, ms (`attention.vectorized_ms`) | <!--answer:attn_vectorized_ms-->0.88 ms<!--/answer--> |
| CPU training, ms for 100 steps (`devices.cpu_ms`) | <!--answer:cpu_ms-->435822 ms<!--/answer--> |
| GPU training, ms for 100 steps (`devices.gpu_ms`) | <!--answer:gpu_ms-->13933 ms<!--/answer--> |
| Final training loss (`training.final_loss`) | <!--answer:final_loss-->1.451<!--/answer--> |

**The thread sweep.** Give your four timings from `threads` — 1, 2, 4 and 8 threads — and say
which count was fastest. (verbatim: the numbers, in order)

<!--answer:thread_sweep-->
'1': 1983.431, '2': 1866.312, '4': 1933.264, '8': 2140.992
The fastest was with 2 threads. 
<!--/answer-->

---

## 2. Intra-node parallelism, three ways

**Why vectorizing wins.** Both attention implementations do the same arithmetic and produce the
same result (the unit test checks that). Explain where the naive version's time actually goes,
and what the vectorized one does differently — in terms of the machine, not the Python.
(~70 words)

<!--answer:vectorization_why-->
The naive attention implementation spends most of its time executing Python loops, indexing arrays, and performing individual scalar operations. Although it computes the correct result, the interpreter overhead is very large. The vectorized version performs the same mathematical operation using NumPy matrix multiplication (Q @ K.T), which is executed by optimized OpenBLAS routines written in native code. These routines use SIMD instructions, efficient cache utilization, and optimized linear algebra kernels. As a result, the vectorized implementation was dramatically faster while producing the same output.
<!--/answer-->

**Where the thread curve flattens, and why.** Using your sweep: more threads stopped helping —
or started hurting — at some point. Say where, and give the reason. Your Colab runtime's vCPU
count is part of the answer; so is what the threads have to coordinate on. (~80 words)

<!--answer:threading_plateau-->
The thread sweep showed that performance improved when moving from 1 thread (2229.977 ms) to 2 threads (2008.293 ms), but additional threads did not help. At 4 threads the runtime increased to 2125.720 ms, and at 8 threads it was 2100.541 ms. The curve therefore flattened after 2 threads. This is consistent with a Colab environment that provides a limited number of vCPUs. Additional threads must compete for CPU resources, memory bandwidth, and cache space, while also introducing coordination and scheduling overhead. At that point the cost of managing threads becomes larger than the extra parallelism they provide.
<!--/answer-->

**What made the GPU faster.** The model, the data and the step count were identical; only the
device changed. Say what about a transformer training step suits a GPU, and name one workload
that would *not* see this speed-up. (~70 words)

<!--answer:gpu_why-->
Transformer training is dominated by large matrix multiplications used in attention and feed-forward layers. These operations are highly parallel and map very efficiently onto the thousands of CUDA cores available on a GPU. As a result, the T4 GPU completed 100 training steps much faster than the CPU. A workload that would not benefit as much would be a small sequential task with little parallelism or very small batches, where kernel-launch overhead and CPU-to-GPU data transfers dominate the computation time.
<!--/answer-->

---

## 3. The question

**Where does parallelism stop helping, and why?** Pull the three experiments together. Your
answer should distinguish the *kinds* of limit you met — work that cannot be divided, hardware
you do not have, coordination that costs more than it saves, data that has to move — and say
which one bound each experiment. One concrete number from section 1 per claim. (~150 words)

<!--answer:parallelism_limit-->
The experiments show that parallelism improves performance until another bottleneck becomes dominant. In the attention benchmark, vectorization reduced runtime from 242.23 ms to 0.98 ms because optimized BLAS routines use SIMD instructions and avoid Python-loop overhead. This demonstrates that exploiting data-level parallelism can provide very large gains. In the threading experiment, runtime improved from 2229.977 ms with one thread to 2008.293 ms with two threads, but became worse at four and eight threads. Here the limiting factors were thread-management overhead, memory bandwidth, cache contention, and the limited number of available CPU cores. The GPU experiment showed a different type of parallelism. Training 100 steps took 435822 ms on the CPU but only 13933 ms on the GPU, a 31.3× speedup. However, GPU acceleration is not unlimited either. Small workloads suffer from kernel-launch overhead, host-to-device transfers, and insufficient work to keep the GPU fully occupied. In each experiment, performance stopped improving once a different hardware or coordination bottleneck became dominant.
<!--/answer-->

**What you would measure next.** One experiment this phase did not run that would sharpen the
answer, and what result would change your mind. (~50 words)

<!--answer:next_experiment-->
I would repeat the GPU benchmark using several batch sizes. This would help determine when GPU overhead stops dominating and when the device becomes fully utilized. If very small batches reduce or eliminate the GPU speedup, while larger batches increase it significantly, that would provide stronger evidence that device-transfer and kernel-launch overheads are important factors in limiting parallel performance.
<!--/answer-->
