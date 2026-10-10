---
id: operating-systems-final-exam-review-questions
title: Final Exam Review Questions
course: operating-systems
lecture: final-exam-review-questions
---

# Final Exam Review Questions

This document provides thorough, exam-ready answers to all final exam review questions for the Operating Systems course, organized by lecture (P3L1 through P4L4). Answers are drawn from the course lectures and the referenced papers (Fedorova et al. on scheduling, Anderson on spinlocks, Eykholt et al. on Solaris adaptive mutexes, Popek & Goldberg and Rosenblum & Garfinkel on virtualization, Birrell & Nelson on remote procedure calls (RPC), Nelson, Welch & Ousterhout on the Sprite file system, and Protic et al. on distributed shared memory). Where relevant, pseudocode, comparison tables, and quantitative formulas are included. Where a lecture diverges from its assigned paper, the lecture's exam-facing version is given first and the paper's account is marked inline as `(Lecture framing: ...; Paper, <Author>: ...)`; paper-only additions are marked `(Paper, <Author>: ...)`.

## P3L1

### How does scheduling work? What are the basic steps and data structures involved in scheduling a thread on the CPU?

Scheduling is the operating system's job of deciding how and when the ready tasks in the system get to run on the shared central processing units (CPUs). It applies to both user-level and kernel-level tasks. The scheduler's single objective is to pick the next task to run from the ready queue, and it is invoked whenever the CPU becomes idle or could usefully be reassigned.

#### When the scheduler runs

The scheduler is dispatched on any of these events:

- A running task completes or exits.
- A running task blocks (for example, it issues an input/output (I/O) request and is moved to a device wait queue), freeing the CPU.
- A new task becomes runnable, or a task returns from a wait queue, which may warrant preempting the current task.
- A timeslice (time quantum) expires on a timesharing system.

#### Core data structure: the runqueue

The central data structure is the **runqueue** (the ready queue). It is only *logically* a queue. Its concrete form is chosen to match the scheduling policy, because the policy and the structure are tightly coupled:

| Policy | Natural runqueue form |
|---|---|
| First-Come-First-Serve (FCFS) | Simple first-in-first-out (FIFO) queue |
| Shortest Job First (SJF) | Ordered queue or balanced tree keyed on run time |
| Priority | One FIFO queue per priority level |
| Multi-level feedback | Several queues, each with its own timeslice and rules |
| Linux Completely Fair Scheduler (CFS) | Red-black tree keyed on virtual runtime |

A structure optimized for one policy is usually a poor fit for another. For FCFS the scheduler needs only the head of the queue; for SJF it must efficiently locate the minimum-runtime task, so a sorted structure or tree is preferable.

#### Steps to put a thread on the CPU

1. The scheduler selects a task from the runqueue according to the policy and removes it.
2. The task is **dispatched**: the operating system (OS) context switches to it, enters user mode, sets the program counter to the task's next instruction, and begins execution.
3. If the policy uses timeslices, a timer is armed so the scheduler regains control when the quantum expires.
4. On preemption, timeslice expiry, or a block, the scheduler saves the task's context and returns it to the appropriate (and possibly different) runqueue, then selects and context switches to the next task.

The decision of *which* task to pick is the scheduling policy; *how* the pick is executed efficiently depends on the runqueue structure.

### What are the overheads associated with scheduling? Do you understand the tradeoffs associated with the frequency of preemption and scheduling/what types of workloads benefit from frequent vs. infrequent intervention of the scheduler (short vs. long timeslices)?

#### The overheads

The dominant overhead is the cost of **context switching** and running the scheduler itself: interrupting the running task, executing the scheduling algorithm, saving the old context, and loading the new one. There are two components:

- **Direct cost**: CPU cycles spent saving and restoring register state and running the scheduler.
- **Indirect cost**: cache pollution. When a new task runs, the previously hot cache is now cold for it, so it suffers cache misses while its working set is refetched. (The direct/indirect split is from the processes lecture.)

A timeslice is only worthwhile when it is **substantially longer than the context-switch time**. If the context switch costs 0.1 seconds and the timeslice is 1 second, roughly 9% of time is overhead; stretching the timeslice to 5 seconds cuts that to about 2%.

#### The frequency tradeoff

Frequent preemption (short timeslices) lowers the time any task waits before first running and makes the system more responsive, but it multiplies context-switch overhead, which lowers throughput and raises average completion time. Infrequent preemption (long timeslices) amortizes overhead and improves throughput and completion time, at the cost of longer waits.

#### Which workloads prefer which timeslice

| Workload | Preferred timeslice | Why |
|---|---|---|
| CPU-bound | Long (ideally infinite) | The user perceives completion, not start, so wait time barely matters. Fewer context switches keep CPU utilization and throughput high. With no preemption at all the metrics are best. |
| I/O-bound | Short | A short quantum lets the task issue its I/O request sooner, then block and yield. This keeps the device busy, hides I/O latency behind other tasks, and keeps user-perceived response time low. |

The subtlety for I/O-bound tasks: when such a task issues a blocking request every quantum, it yields *voluntarily* before the timeslice expires, so lengthening the timeslice changes nothing for a pure-I/O mix. The timeslice length only becomes visible when I/O-bound and CPU-bound tasks are mixed. If a CPU-bound task holds a long timeslice, a co-resident I/O-bound task is forced to wait for that quantum to expire, its I/O latency can no longer be hidden, device utilization drops, throughput falls, and its wait time balloons. That is precisely why a shorter timeslice helps the mixed case.

### Can you work through a scenario describing some workload mix (few threads, their compute and I/O phases) and for a given scheduling discipline compute various metrics like average time to completion, system throughput, wait time of the tasks...

#### The metric definitions

Let tasks arrive (for simplicity) at time 0. For each task record its **start** time (first instant on the CPU) and its **finish** (completion) time.

- **Throughput** = number of tasks / total time to finish all tasks.
- **Average completion time** = mean of (finish_i - arrival_i) over all tasks.
- **Average wait time** = mean of (start_i - arrival_i) over all tasks.
- **CPU utilization** = useful CPU time / total time, where total time is the useful time plus the context-switch overhead. This is the lecture's definition, given for a quiz where the CPU is never idle. If the CPU sits idle, for example while a lone task waits on I/O, the total time is the elapsed time, which also counts that idle time.

Two rules that are easy to forget:

- Context switching takes time; charge one every time the CPU changes from one task to another (after a preemption, a block, or a completion), but not when the timer fires and the same task keeps running.
- An I/O-bound task that blocks cannot hide its latency if there is no other runnable task to switch to, so the device service time must be added to the timeline in that case.

#### Worked example 1: three tasks, run-to-completion, arrive at 0

T1 = 1s, T2 = 10s, T3 = 1s, arriving T1 then T2 then T3. Ignore context-switch cost.

**FCFS** (order T1, T2, T3):

| Task | Start | Finish |
|---|---|---|
| T1 | 0 | 1 |
| T2 | 1 | 11 |
| T3 | 11 | 12 |

- Throughput = 3 / 12 = 0.25 tasks/s.
- Average completion = (1 + 11 + 12) / 3 = 8.00 s.
- Average wait = (0 + 1 + 11) / 3 = 4.00 s.

**SJF** (order T1, T3, T2):

| Task | Start | Finish |
|---|---|---|
| T1 | 0 | 1 |
| T3 | 1 | 2 |
| T2 | 2 | 12 |

- Throughput = 3 / 12 = 0.25 tasks/s.
- Average completion = (1 + 2 + 12) / 3 = 5.00 s.
- Average wait = (0 + 1 + 2) / 3 = 1.00 s.

Throughput is unchanged (same total work), but SJF improves both completion and wait by front-loading the short jobs. The catch is that SJF assumes the run times are known in advance, which is unrealistic; in practice they are estimated from heuristics such as the last run time or a windowed average of recent runs.

**Round robin, timeslice = 1s** (same arrival): T1 runs 0 to 1 and finishes; T2 runs 1 to 2 then is preempted; T3 runs 2 to 3 and finishes; T2 resumes 3 to 12 (nothing left to preempt it) and finishes.

- Average completion = (1 + 12 + 3) / 3 = 5.33 s.
- Average wait = (0 + 1 + 2) / 3 = 1.00 s.

Round robin matches SJF's wait time and comes close on completion time without needing any a priori knowledge of run times.

#### Worked example 2: CPU-bound timeslice sizing with context-switch cost

Two CPU-bound tasks of 10s each, context switch = 0.1s.

- **Timeslice = infinite (run to completion):** T1 (0 to 10), switch, T2 (10.1 to 20.1). Average wait = (0 + 10.1) / 2 = 5.05 s; average completion = (10 + 20.1) / 2 = 15.05 s. (Ignoring that single switch gives 5.00 s and 15.00 s.)
- **Timeslice = 1s:** the two tasks interleave 1s at a time with a 0.1s switch at each of the 19 task changes, so total time is 20 + 19 x 0.1 = 21.9s. Average wait drops to (0 + 1.1) / 2 = 0.55 s, but throughput falls to 2 / 21.9 = 0.091 tasks/s and average completion rises to (20.8 + 21.9) / 2 = 21.35 s because of the repeated switch cost.

This is the quantitative basis for "CPU-bound tasks want long timeslices." (Lecture note on the course graphic: the 1 s case's average completion is 21.35 s, not the graphic's 20.85 s, and the 5 s case's average wait is 2.55 s, not 3.05 s. The 5 s case is worked in the Final Exam Supplementary Questions document.)

#### Worked example 3: a mixed CPU/I/O timeline

Two tasks, 10s of work each, context switch = 0.1s; each issues an I/O request every 1s of compute and the I/O takes 0.5s. If both are I/O-bound, each yields after 1s regardless of the timeslice, so a 1s and a 5s timeslice produce identical timelines and metrics. Make T1 CPU-bound and T2 I/O-bound and the picture changes: with a 5s timeslice T1 holds the CPU, T2 cannot issue its request until T1's quantum expires, its 0.5s I/O latency is no longer overlapped with T1's compute, total execution time grows, throughput falls, and T2's wait time rises. With a 1s timeslice the two interleave, T2's I/O overlaps T1's compute, and device utilization stays high. This is the mixed case that argues for short timeslices for I/O-bound work.

#### Worked example 4: CPU and I/O utilization in round robin

Single CPU; 10 I/O-bound tasks that each issue an I/O after every 1 ms of CPU, with each I/O taking 10 ms; 1 CPU-bound task; context switch 0.1 ms; the I/O device can serve any number of requests at once; all tasks are long-running; round robin.

One steady-state round: each I/O-bound task runs 1 ms and blocks on its I/O, then the CPU-bound task runs one full timeslice. Every run is followed by a 0.1 ms context switch, so a round has 11 switches.

```
CPU utilization = useful CPU time / (useful CPU time + context-switch time)

timeslice  1 ms:  (10 x 1 + 1)  / (11 x 1.1)         = 11 / 12.1 = 0.909  ~ 91%
timeslice 10 ms:  (10 x 1 + 10) / (10 x 1.1 + 10.1)  = 20 / 21.1 = 0.948  ~ 95%
timeslice 20 ms:  (10 x 1 + 20) / (10 x 1.1 + 20.1)  = 30 / 31.1 = 0.965  ~ 96%
```

The rounds repeat unchanged because every I/O finishes before its task's next turn. With a 20 ms timeslice, task Tk (k = 1..10) issues its I/O at k + 0.1(k - 1) ms into the round, so T10 issues at 10.9 ms and its I/O is done at 20.9 ms, while the CPU-bound task runs until 31.0 ms.

**I/O utilization** (fraction of time with at least one I/O outstanding) for the 20 ms timeslice: the first I/O starts at 1.0 ms and the last one ends at 20.9 ms, so the device is busy for 20.9 - 1.0 = 19.9 ms of each 31.1 ms round.

```
I/O utilization = 19.9 / 31.1 = 0.640  ~ 64%
```

Check: the device is idle from 20.9 ms until the next round's first I/O at 31.1 + 1.0 = 32.1 ms, which is 11.2 ms, and 19.9 + 11.2 = 31.1.

I/O utilization for the other timeslices, by the same method: with 1 ms the next round's first I/O (13.1 ms) starts before the last one ends (20.9 ms), so the device is never idle, about 100%; with 10 ms it is idle from 20.9 to 22.1 ms, 19.9 / 21.1 = 0.943, about 94%; with 20 ms, 64%. The longer timeslice gives the better CPU utilization; the shorter one keeps the I/O device busier. With a 20 ms slice the device is idle for about half of the CPU-bound slice (20.9 to 31.0 ms). (The lecture's quiz answer says the I/O device "cannot do anything" while the CPU-bound task runs its full 10 ms; under this example's model the I/Os already in flight keep the device busy until 20.9 ms, 0.1 ms before the 10 ms CPU-bound slice ends at 21.0 ms.)

#### Worked example 5: round robin with I/O and context-switch cost

Three tasks arrive at t = 0 in the order T1, T2, T3. T1 needs 3 ms of CPU and issues one I/O after its first 1 ms; T2 and T3 are CPU-bound and need 4 ms each. I/O takes 5 ms; a context switch costs 0.5 ms (none before the first task); round robin with a 2 ms timeslice; a task returning from I/O joins the tail of the queue.

| Interval (ms) | CPU |
|---|---|
| 0 to 1 | T1 (issues its I/O, which completes at 1 + 5 = 6) |
| 1 to 1.5 | switch |
| 1.5 to 3.5 | T2 (2 ms left) |
| 3.5 to 4 | switch |
| 4 to 6 | T3 (2 ms left) |
| 6 to 6.5 | switch |
| 6.5 to 8.5 | T2, finishes |
| 8.5 to 9 | switch |
| 9 to 11 | T1 (2 ms left), finishes |
| 11 to 11.5 | switch |
| 11.5 to 13.5 | T3, finishes |

At t = 6 the queue holds T2 (waiting since 3.5), then T1 (back from I/O at 6) and T3 (preempted at 6); the T1/T3 tie is taken as T1 first. Breaking it the other way swaps which of T1 and T3 finishes at 11 and which at 13.5, and changes none of the metrics. T1's I/O (1 to 6 ms) overlaps the compute of T2 and T3, so the CPU is never idle.

- Total time = 3 + 4 + 4 = 11 ms of useful work + 5 switches x 0.5 ms = 13.5 ms.
- Throughput = 3 / 13.5 ms = 0.22 tasks/ms (about 222 tasks/s).
- Average completion = (8.5 + 11 + 13.5) / 3 = 33 / 3 = 11.00 ms.
- Average wait = (0 + 1.5 + 4) / 3 = 5.5 / 3 = 1.83 ms (T1 starts at 0, T2 at 1.5, T3 at 4).
- CPU utilization = 11 / 13.5 = 0.815, about 81.5%.

### Do you understand the motivation behind the multi-level feedback queue, why different queues have different timeslices, how do threads move between these queues... Can you contrast this with the O(1) scheduler? Do you understand what were the problems with the O(1) scheduler which led to the CFS?

#### Motivation for the multi-level feedback queue (MLFQ)

The scheduler cannot know in advance whether a task is CPU-bound or I/O-bound, and a task's behavior can change over its lifetime. The MLFQ is a single structure that holds several queues, each with a different timeslice and its own scheduling rules, and it *learns* which queue a task belongs in by observing its behavior. It is not merely a stack of priority queues; the feedback mechanism is the point.

#### Why different queues have different timeslices

Different tasks have different needs, so the queues offer different quanta:

- The **topmost queue has the shortest timeslice**, suited to I/O-bound tasks. Because an I/O-bound task issues a blocking request and yields quickly, a short quantum lets it get on and off the CPU fast, hiding I/O latency and keeping the device busy.
- **Lower queues have longer timeslices**, suited to CPU-bound tasks, which are penalized by frequent context switches and benefit from longer uninterrupted runs.

The lecture's example: the most I/O-intensive tasks go in a queue with an 8 ms timeslice, mixed tasks in a 16 ms queue, and CPU-intensive tasks in a queue with an infinite timeslice (effectively FCFS). The I/O-intensive queue has the highest priority and is checked first; the CPU-bound queue is checked last.

#### How threads move between queues

- A new task enters at the **top** (shortest timeslice).
- If a task **yields or blocks before its quantum expires**, that confirms it is I/O-bound; it stays at (or is returned to) that short-timeslice queue.
- If a task **uses its entire quantum and must be preempted**, it is more CPU-bound than assumed, so it is pushed **down** to a queue with a longer timeslice. Repeated preemption pushes it further down.
- If a task sitting in a lower queue starts yielding early due to I/O waits, the scheduler **boosts** it back up to a shorter-timeslice queue.

The feedback signal is simply preemption (CPU-bound) versus voluntary yield (I/O-bound). Solaris uses an MLFQ with 60 levels and its own promotion/demotion rules.

#### The Linux O(1) scheduler

The O(1) scheduler (introduced in Linux 2.5) selects and enqueues a task in **constant time regardless of the number of tasks**. It is preemptive and priority-based with **140 priority levels**:

- **0 to 99**: real-time priorities.
- **100 to 139**: timesharing priorities. User tasks default to 120 and are adjusted by a **nice value** from -20 to +19 (mapping to 100 through 139).

As in MLFQ, each priority level has an associated timeslice, but the assignment is inverted from the naive intuition: the scheduler gives the **smallest timeslices to the lowest-priority (CPU-bound) tasks** and the **largest timeslices to the higher-priority interactive tasks**. The feedback rule is based on **sleep time** (time spent idle or waiting): a task that sleeps more is treated as interactive and has its priority boosted (priority - 5); a task that sleeps little is treated as compute-bound and is penalized (priority + 5), bounded within the timesharing range.

The runqueue is two arrays of pointers, **active** and **expired**:

- The scheduler always picks from the **active** array, using a bitmask-and-find-first-set-bit trick to locate the highest-priority non-empty level in constant time.
- A task that yields or is preempted with time left in its quantum returns to the **active** array at its level.
- A task that **exhausts its entire timeslice** moves to the **expired** array.
- Only when the active array is empty do the two arrays **swap**.

Giving the lowest-priority tasks the smallest timeslices here is deliberate: since they only run after all higher-priority tasks, a small quantum ensures they do not block the important tasks for long once they do get the CPU.

#### Worked example: O(1) priorities 110 and 135

T1 has priority 110 and T2 has priority 135. Both are in the timesharing range 100 to 139, where a lower number means a higher priority.

- **Serviced first**: T1, because 110 < 135.
- **Longer quantum**: T1. O(1) gives the largest timeslices to high-priority (interactive) tasks and the smallest to low-priority (CPU-bound) tasks.
- **T2 uses its whole quantum without blocking**: it slept little, so it is treated as CPU-bound and penalized by +5. The numeric value **increases** (from 135 it can only reach 139, the bottom of the range), so T2's priority gets worse.
- **T2 blocks for I/O before its quantum expires**: it slept, so it is treated as interactive and boosted by -5. The numeric value **decreases** (135 to 130), so T2's priority gets better.

#### Why O(1) gave way to CFS

The structural flaw: once a task lands in the expired array it cannot run again until **every** task in the active array has exhausted its timeslice. For an interactive, latency-sensitive application (the canonical example is a voice call such as Skype), this introduces unacceptable **jitter**. More broadly, the O(1) scheduler made no real **fairness** guarantee: it did not ensure a task received CPU time in proportion to its priority over a given interval. These problems motivated the **CFS**, the default for non-real-time tasks since Linux 2.6.23.

#### The CFS replacement

CFS keeps its runnable tasks in a **red-black tree** (a self-balancing binary tree) ordered by **vruntime** (virtual runtime), the time a task has spent running, tracked to nanosecond granularity. Nodes to the left have smaller vruntime (more deserving of the CPU); nodes to the right have larger vruntime. The algorithm:

1. Schedule the **leftmost** node (least vruntime), which takes constant time to find.
2. Periodically increment the running task's vruntime and compare it to the leftmost node's. If the running task still has the smallest vruntime it keeps running; otherwise it is preempted and reinserted into the tree at its new position.
3. Priority is encoded in the **rate** at which vruntime advances: for low-priority tasks vruntime advances quickly (time passes "faster," so they are checked and preempted sooner); for high-priority tasks it advances slowly (they run longer before being overtaken).

Selection is O(1); insertion is O(log n) in the total number of tasks in the system. At typical loads the log(n) insertion cost is acceptable; past some number of tasks it may limit CFS's scalability.

### Thinking about Fedorova's paper on scheduling for chip multi processors, what's the goal of the scheduler she's arguing for? What are some performance counters that can be useful in identifying the workload properties (compute vs. memory bound) and the ability of the scheduler to maximize the system throughput?

#### The goal of the scheduler

Fedorova argues that chip multithreading (CMT) hardware, where several hardware threads share a core's pipeline, needs a scheduler that **maximizes system throughput by managing resource contention**, not just by balancing load. (Lecture framing: CMT is one more name for hyperthreading; Paper, Fedorova et al.: CMT means chip multiprocessing combined with hardware multithreading.) On such a platform each hardware context looks to the OS like a logical processor, and co-scheduled threads compete for the shared **processor pipeline**. The scheduler's job is to assign threads to contexts so that pipeline contention is minimized and overall utilization is maximized. (Paper, Fedorova et al.: the headline simulation result is that a CMT-aware scheduler can improve application performance by as much as a factor of two over a naive one.)

The key insight is that the best mix co-schedules threads with **complementary** resource needs. Co-scheduling two compute-bound threads makes them contend for the pipeline and each degrades (roughly by half in the two-thread model) while the memory system sits idle. Co-scheduling two memory-bound threads leaves the pipeline idle while both wait on memory. A **mix of one compute-bound and one memory-bound thread** keeps both the pipeline and the memory system busy and is the best case.

#### Instructions per cycle (IPC), and the proposed cycles per instruction (CPI) metric

Utilization is usually read through **IPC**. Under the lecture's model each thread can issue one instruction per cycle, so per core the maximum IPC is 1; a compute-bound thread approaches IPC = 1, and a memory-bound thread, stalled on memory, has an IPC well below 1. In the four-core experiment the aggregate IPC maxes out at 4.

Fedorova proposes using **CPI**, the reciprocal of IPC, as the scheduling signal. A compute-bound thread completes an instruction almost every cycle, so its CPI is about 1; a memory-bound thread stalls for many cycles per instruction, so its CPI is high. (Lecture framing: the lecture says Fedorova "speculates" that CPI is useful and frames high CPI as "takes many cycles, therefore memory-bound"; Paper, Fedorova et al.: more assertive, saying mean CPI "gives us a useful window into the dynamic instruction mix" and "nicely captures average instruction delay," and reasons through single-threaded CPI, the CPI a thread would show on a dedicated core, where a high value means low pipeline resource demand.)

#### Worked example: highest IPC and CPI on a shared-bus quad-core

Quad-core machine, one memory module on a shared bus; a CPU instruction takes 1 cycle and a memory instruction takes 4 cycles.

- **Highest IPC = 4**: all four cores run pure compute instructions, each completing one instruction per cycle: 4 x 1 = 4.
- **Highest CPI = 16**: all four cores issue memory instructions. The shared bus and the single memory module serve one reference at a time, so the four 4-cycle references are serialized and a core can wait 4 x 4 = 16 cycles to complete one instruction. Without contention a memory-bound core would see a CPI of 4; the extra factor of 4 comes from the bus. (The lecture does not compute this value; this answer combines the 4-cycle memory access with the synchronization lecture's point that a shared bus carries one memory reference at a time.)

CPI does not add across cores. In that worst case the machine as a whole completes 4 instructions every 16 cycles (aggregate IPC 0.25); the 16 is the per-core figure.

#### The CPI experiment and its conclusion

Because the real processor has no CPI counter, she uses a simulator modeling 4 cores with 4 hardware contexts each, 16 contexts total. (Lecture framing: the lecture calls this a "4-way simultaneous multithreading (SMT)" platform; Paper, Fedorova et al.: it actually models fine-grained multithreading, one set of functional units interleaving threads with a context switch every cycle and at most one instruction issued per cycle, and explicitly names SMT as the design it did *not* build.) The course treats SMT, hyperthreading, and CMT as synonyms. She builds a synthetic workload of 16 threads with CPIs of 1, 6, 11, and 16 (four of each), where CPI = 1 is the most compute-bound and CPI = 16 the most memory-bound, and runs four schedules that place different mixes on each core, using IPC as the metric.

The result: schedules that spread high- and low-CPI threads **across** cores (a well-mixed assignment) kept the pipeline well utilized and produced high IPC, while schedules that clustered similar-CPI threads onto the same core produced low IPC. (Paper, Fedorova et al.: the balanced schedules perform about twice as well as the fully clustered one and about 1.5 times better than the partially clustered one. In the bad schedules the cores packed with CPI-1 threads are saturated while the other cores are under-utilized.) The exam-facing conclusion is that **scheduling threads with mixed CPI values yields higher platform utilization**.

She then asks whether this synthetic spread is realistic by profiling real benchmarks. The exam-facing takeaway is that **real CPI values cluster together rather than spreading out the way the synthetic workload did, so CPI by itself may not be an instructive scheduling metric in practice**. (Lecture framing: this pessimistic conclusion, and the "2.5 to 4.5" clustering range, come from the lecture graphic; Paper, Fedorova et al.: optimistic, it says measured CPI "can vary by an order of magnitude among applications," that near-term CPI is predictable from recent behavior, and that building a CPI-balancing scheduler "should be a simple matter of engineering." The paper's own stated limitations are different: CPI does not reveal *which* resource threads contend for, such as the cache hierarchy or a floating-point unit, and CPI measured on an already-busy system is perturbed by existing contention.) The lecture's skeptical conclusion is retained as the exam answer because it aligns with Fedorova's later USENIX 2005 work, which found L2 cache contention, not pipeline CPI, to be the dominant effect.

#### Useful performance counters

Modern platforms expose **hardware counters** that update as the processor executes, read through interfaces such as oprofile or the Linux `perf` tool. The ones useful for classifying a thread and judging utilization:

- **Instructions retired**, from which IPC can be computed: IPC near 1 suggests compute-bound; low IPC suggests memory-bound. The processor Fedorova used had no CPI counter, and computing CPI as 1 / IPC in software would have cost too much, so she simulated a processor that had one.
- **Cache miss counters** (L1, L2, last-level cache (LLC)): a high LLC miss rate suggests the thread is memory-bound, though it can instead mean a cold cache after the thread has entered a new execution phase; few misses suggest compute-bound.
- **Power/energy counters**: additional input for the scheduler's model.

Software sleep-time tracking, used earlier to tell interactive from compute-bound tasks, does not work here: a thread stalled on memory is not sleeping on a software queue, and software accounting is far too slow when a hardware context switch costs only cycles. Schedulers therefore combine several counters, often through platform-specific models trained on known workloads, to pick a thread mix that keeps all system components busy with minimal mutual interference.

## P3L2

### How does the OS map the memory allocated to a process to the underlying physical memory? What happens when a process tries to access a page not present in physical memory? What happens when a process tries to access a page that hasn't been allocated to it? What happens when a process tries to modify a page that's write protected/how does COW work?

#### Mapping virtual to physical memory

The OS gives each process its own **virtual address space** and maps it to physical dynamic random-access memory (DRAM) using **page tables**, which it maintains per process. The virtual address space is divided into fixed-size **pages**; physical memory is divided into **page frames** of the same size. A page table maps pages to frames: a virtual address is split into a **virtual page number (VPN)** and an **offset**; the VPN indexes the page table to produce a **physical frame number (PFN)**, and the PFN combined with the offset gives the exact physical address. Keeping page and frame sizes equal means only the frame's base needs translating; the offset carries straight through.

The hardware **memory management unit (MMU)** performs the translation on every reference and uses the page table entry's bits to validate it. On x86 a dedicated register (**CR3**) points to the active process's page table, and it is reloaded whenever the OS switches to a different process.

Physical memory is assigned lazily by **allocation on first touch**: when a process first accesses a newly allocated virtual region, the OS takes a free frame and creates the page table entry at that moment, so memory that is reserved but never touched costs no physical frames.

#### Access to a page not present in physical memory

Each page table entry has a **present (valid) bit**. If a page has been swapped out to disk, its present bit is 0. When the process accesses it, the MMU sees present = 0 and raises a **page fault**, trapping into the kernel. The page fault handler recognizes the page lives on secondary storage, brings it back into a free frame, and **re-establishes the mapping**, which will almost certainly point to a different PFN than before (the whole point of virtual addressing). The faulting instruction's program counter is then reset so the reference re-executes and now succeeds.

#### Access to a page not allocated to the process

The MMU again raises a fault, but the handler determines the virtual address is **not part of any valid region** of the process's address space. This is an illegal access; the OS typically delivers a segmentation violation (**SIGSEGV**) to the offending process, which usually terminates it. The distinction from the previous case is made by consulting the error code and the faulting address (on x86 the faulting address is placed in the **CR2** register and an error code is pushed on the kernel stack).

#### Modifying a write-protected page, and copy-on-write

Page table entries carry **protection bits** (read / write / execute). Writing a page marked read-only makes the MMU raise a page fault (a protection violation, which the error code records). Normally that is punitive and ends the program, but the mechanism is also exploited productively for **copy-on-write (COW)**, most notably on `fork`:

1. Rather than physically copy the parent's entire address space into the child, the OS points the child's page tables at the **same physical frames** as the parent and marks those frames **read-only (write-protected)** for both.
2. As long as either process only reads, they safely share one copy, which is cheap and fast.
3. When one of them attempts a **write**, the MMU raises a page fault and traps into the kernel. The kernel now **copies that single page** into a new frame, updates the writing process's page table entry to point to the private copy with write permission, and lets the write proceed.

COW thus defers and minimizes copying: only the pages that are actually written are ever duplicated, and purely static regions shared between parent and child are never copied at all.

### How do we deal with the fact that processes address more memory than physically available? What's demand paging? How does page replacement work?

#### Why the problem exists

A process's virtual address space can be far larger than physical DRAM. On a 32-bit architecture each process can address 2^32 = 4GB; with 8GB of random-access memory (RAM), three processes could each ask for 4GB and together demand far more than exists. The resolution is **swapping / demand paging**: physical memory holds only the pages currently in use, and the rest live on secondary storage (disk).

#### Demand paging

Under demand paging the OS **swaps pages out to disk** when the amount of occupied memory reaches a threshold (and CPU usage is low enough), choosing pages that have not been used recently. Swapping a page out clears its **present bit** to 0. A later access to that page makes the MMU trap into the kernel; the OS allocates a free frame, reads the page back from disk, and re-establishes the mapping. The restored page's physical address is generally **different** from where it lived before, which is exactly why virtual addresses are used. After the page is back, the program counter is reset to the trapping instruction and the reference completes successfully.

#### Page replacement

When memory is under pressure a **page-out (swap) daemon** chooses victim pages to evict. The guiding policy is **least recently used (LRU)**: a page used recently is likely to be used again soon, so evict the one not used for the longest time. Two page table entry bits inform the choice:

- The **access (reference) bit** indicates whether a page has been accessed, approximating recency for LRU.
- The **dirty bit** indicates whether a page has been written since it was brought in. A clean page can be dropped without a disk write (its on-disk copy is still valid), while a dirty page must be written back. Since disk writes are expensive, the daemon prefers to evict clean pages.

Replacement is typically triggered when free memory falls below a threshold, and may also prefer pages that will not be needed soon. Linux by default uses a variant of LRU with a **second chance**: it makes **two scans** of the pages before deciding to swap one to disk, giving recently referenced pages an opportunity to survive an eviction pass.

### How does address translation work? What's the role of the TLB?

#### The translation path

Every virtual address issued by the CPU is first presented to the **translation lookaside buffer (TLB)**, a small hardware cache of recent virtual-to-physical translations held in the MMU. If the TLB holds the entry (a **TLB hit**), the physical address is produced immediately and the full page table need not be consulted. On a **TLB miss**, the full page table lookup is performed; on x86 the hardware walks the page table, writes the result into the TLB, and the access then proceeds through the TLB. The OS maintains the page tables, but accesses are serviced through the TLB.

#### How the page table produces an address

In the simplest single-level scheme, the virtual address is a **VPN** plus an **offset**. The VPN indexes the page table to yield a **PFN**; the PFN concatenated with the offset is the physical address. The TLB entry also carries the **protection and validity bits**, so the MMU can validate the access and raise a fault directly from a TLB hit without touching memory.

#### Why the TLB matters

A single-level page table already requires **two memory accesses per reference**: one to read the page table entry, one for the data itself. With a hierarchical (multi-level) page table the number of accesses grows with the number of levels, so a four-level table needs four page-table reads before the data read. The TLB collapses all of that into a **single lookup** on a hit. Despite being small, the TLB achieves a high hit rate because memory references exhibit strong **temporal and spatial locality**. On modern x86 cores the TLB is split, for example a 64-entry data TLB and a 128-entry instruction TLB per core, backed by a shared 512-entry second-level TLB.

### Do you understand the relationships between the size of an address, the size of the address space, the size of a page, the size of the page table...

#### The general relationships

Let the address be **X bits** and the page offset be **Y bits** (so the page size is 2^Y bytes). Then:

- **Addressable space** = 2^X bytes (the number of distinct addresses).
- **Offset / page size**: a Y-bit offset gives a page of **2^Y bytes**.
- **Number of VPNs / page table entries** = 2^X / 2^Y = **2^(X-Y)** entries, because the top (X - Y) bits form the VPN and a flat page table needs one entry per VPN.
- **Page table size** = number of entries x entry size = **2^(X-Y) x (entry size)**.

#### The 32-bit worked example

With X = 32 and 4KB pages (Y = 12):

- Addressable space = 2^32 = 4GB.
- Entries = 2^(32-12) = 2^20 (about one million).
- Each entry holds a PFN plus flag bits and is **4 bytes** on a 32-bit architecture.
- Page table size = 2^20 x 4 bytes = **4MB**, per process.

With 2MB large pages (Y = 21) on the same 32-bit single-level table:

```
4KB pages:  2^32 / 2^12 = 2^20 = 1,048,576 entries   (x 4 bytes = 4MB)
2MB pages:  2^32 / 2^21 = 2^11 = 2,048 entries       (x 4 bytes = 8KB)
```

The large-page table is 2^20 / 2^11 = 2^9 = 512 times smaller, the lecture's factor of 512.

#### The 64-bit blow-up

With X = 64, 4KB pages, and 8-byte entries, a flat table would need 2^3 x 2^64 / 2^12 = 2^55 bytes, on the order of **32PB per process**. This is why flat tables are abandoned for hierarchical ones. Two points to keep in mind: a page table is a **per-process** structure, and a real process uses only a small fraction of its theoretical address space, yet a flat table reserves an entry for **every** VPN whether used or not, which is precisely the waste hierarchical tables eliminate.

#### Small-machine example: 12-bit addresses

For an X-bit address split into a VPN of p bits and an offset of d bits, X = p + d, the page size is 2^d, and a single-level table has 2^p = 2^(X-d) entries. On a 12-bit architecture:

```
32-byte pages:   d = 5, p = 12 - 5 = 7  ->  2^7 = 128 entries
128-byte pages:  d = 7, p = 12 - 7 = 5  ->  2^5 = 32 entries
512-byte pages:  d = 9, p = 12 - 9 = 3  ->  2^3 = 8 entries
```

Larger pages mean fewer virtual pages and a smaller page table.

### Do you understand the benefits of hierarchical page tables? For a given address format, can you workout the sizes of the page table structures in different layers?

#### The benefit

A hierarchical (multi-level) page table maps the address space **without an entry for every VPN**. A two-level table has an outer **page table directory** whose entries point to inner **page tables**, each of which maps a smaller slice of the address space and points to actual frames. Inner tables are created only for virtual regions that are actually used, so **gaps in the address space cost nothing**: if a span the size of one inner table's coverage is unallocated, the corresponding directory entry is simply null and no inner table exists. The amount of mapping the OS maintains then tracks the memory the process actually uses, rather than its theoretical maximum. The tradeoff is **more memory accesses per translation** (one per level) and therefore higher translation latency, which the TLB mitigates.

Adding more levels makes each inner structure cover a smaller region, so gaps are more likely to align with a structure's granularity and let whole directories go unallocated. This matters most on **64-bit** platforms, where address spaces are enormous and sparse, so two, three, and four-level tables are used to keep the structures small.

#### Working the sizes from an address format

Split the virtual address into index fields, one per level, plus the offset. Each field's bit width gives the number of entries in that level's structure, and the offset width gives the page size.

**Example A (32-bit, split 12 / 10 / 10):** outer index 12 bits, inner index 10 bits, offset 10 bits.

- The **directory** holds 2^12 entries, so the OS can maintain up to 2^12 inner page tables.
- Each **inner page table** holds 2^10 entries.
- Each inner entry addresses 2^10 bytes (the page size).
- Therefore each inner page table maps 2^10 x 2^10 = 2^20 bytes = **1MB** of the address space. Any unallocated 1MB-aligned gap needs no inner table at all.

**Example B (the multi-level reduction, 12-bit addresses, offset 6):** address split 2 / 4 / 6, so pages are 2^6 = 64 bytes. A flat table with a 6-bit VPN needs 2^6 = 64 entries no matter what is used. In the two-level scheme each of the 4 outer entries covers 2^(4+6) = 1KB of the space. For a process using only the first 2KB and the last 1KB, one outer entry maps to an unallocated 1KB region and needs no inner table; the other three inner tables hold 2^4 = 16 entries each, for 48 entries total, a 25% reduction over the flat 64-entry table.

The procedure generalizes: for each level, entries = 2^(index bits for that level); the coverage of one entry at a given level = (page size) x the product of the entry counts of all levels below it.

## P3L3

### For processes to share memory, what does the OS need to do? Do they use the same virtual addresses to access the same memory?

#### What the OS must do

Separate processes each have their own virtual address space, backed by their own page tables, so by default a physical page that belongs to one process is unreachable from another. To let two or more processes share memory, the OS has to make a region of physical memory reachable from each participating address space. Concretely:

1. Allocate a set of physical frames to serve as the shared region. These frames do not have to be physically contiguous.
2. For each participating process, install page table entries that map some range of that process's virtual addresses onto those same physical frames.
3. Enforce the usual protection bits (read/write/execute) and keep the mapping valid until the processes detach or the segment is destroyed.

Once those mappings exist, reads and writes that land in the shared range are visible to every process attached to the region, with no further OS involvement. System calls are needed only during setup and teardown.

#### Mechanisms

- **System V (SysV) shared memory**: the OS maintains shared memory as *segments* identified by a system-wide key. A process creates or opens a segment (`shmget`), the key is generated so independent processes can agree on it (`ftok`), the segment is attached into the address space (`shmat`), detached (`shmdt`), and controlled or destroyed (`shmctl` with `IPC_RMID`). Segments are system-wide persistent resources: a segment survives detachment and lives until explicitly destroyed or the system reboots. This differs from ordinary process-local memory, which is reclaimed when the process exits. The OS caps the number and total size of segments; Linux currently allows 4000 segments, some older OSes allowed as few as 6, and earlier Linux versions allowed 128.
- **Portable Operating System Interface (POSIX) shared memory**: uses files rather than segments. The "files" live in the `tmpfs` in-memory filesystem, so the OS reuses file data structures to represent pages of physical memory. A region is created or opened with `shm_open`, mapped with `mmap`, unmapped with `munmap`; `shm_unlink` removes the backing object. Because a file descriptor names the region, no key-generation step is needed. Linux has supported POSIX shared memory since the 2.4 kernel; despite being the standard, it is less widely supported than the SysV application programming interface (API).
- **Memory-mapped files**: a file mapped into multiple address spaces is another route to the same effect.

The SysV life cycle below uses the real signatures: the lecture writes `shmget(shmid, ...)` and `shmdt(shmid)`, but `shmget` takes the `ftok` key and `shmdt` takes the attached address:

```c
key_t key = ftok(argv[0], 120);                   // same file and id give the same key; argv[0] does so only if every process resolves it to the same file; a fixed absolute path is safer
if (key == -1) { return 1; }                      // e.g. the file does not exist
int shmid = shmget(key, 1024, IPC_CREAT | 0666);  // create or open a 1KB segment
if (shmid == -1) { return 1; }                    // e.g. segment limit hit, or an existing segment is smaller
char *addr = shmat(shmid, NULL, 0);               // NULL: the OS picks the virtual address
if (addr == (void *)-1) { return 1; }             // failure is (void *)-1, not NULL
// ... read and write through addr ...
shmdt(addr);                                      // detach; the segment still exists
shmctl(shmid, IPC_RMID, NULL);                    // mark for destruction, freed after the last detach; one process does this
```

The POSIX life cycle, where processes agree on the `shm_open` name instead of an `ftok` key and `ftruncate` sizes a new object:

```c
int fd = shm_open("/myshm", O_CREAT | O_RDWR, 0666);
if (fd == -1) { return 1; }
if (ftruncate(fd, 1024) == -1) { return 1; }
char *addr = mmap(NULL, 1024, PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0);
if (addr == MAP_FAILED) { return 1; }
// ... read and write through addr ...
munmap(addr, 1024);                               // detach
close(fd);                                        // drops only this process's descriptor
shm_unlink("/myshm");                             // frees the object; one process does this
```

#### Do processes use the same virtual addresses?

No, not by default. The virtual addresses each process uses to reach the shared region are independent and are typically different. With `shmat` the programmer may request a specific virtual address, but passing `NULL` lets the OS pick whatever addresses are convenient in that process. What matters is the mapping, not the address value: the OS arranges that some subset of each process's virtual addresses resolves, through that process's own page tables, to the same physical frames. The physical backing is shared; the virtual addresses pointing at it are per-process.

A direct consequence for programmers: you cannot store a raw pointer (an absolute virtual address) inside the shared region and expect another process to dereference it correctly, because that address is only meaningful in the writer's address space. Shared data structures must use offsets relative to the start of the region, not absolute pointers.

### For processes to communicate using a shared memory-based communication channel, do they still have to copy data from one location to another? What are the costs associated with copying vs. (re-/m)mapping? What are the tradeoffs between message-based vs. shared-memory-based communication?

#### Is copying eliminated?

Copying is reduced but not necessarily eliminated. The goal of both message-based and memory-based inter-process communication (IPC; not the instructions-per-cycle IPC of P3L1) is to move data from one process's address space to another's. With shared memory, the data is only visible to the peer if it physically resides in the shared region. If a process produces data somewhere else in its own address space, it must copy that data into the shared region before the peer can see it, and the peer may copy it back out. The copy is avoided only when a process allocates and operates on the data in place within the shared region to begin with. One common case where a copy is saved entirely: if a process only needs to *read* arguments the peer left in the region, it can work on them in place rather than copy them elsewhere first.

So the honest statement is: shared memory removes the *mandatory* kernel-mediated copies of message passing, but any copies the application does to marshal data into and out of the shared region remain the application's responsibility.

#### Copy cost vs. map cost

| | Message-based (copy) | Shared-memory (map) |
|---|---|---|
| What the CPU spends cycles on | Copying data into and out of the kernel channel on every send/receive | Mapping physical pages into address spaces (setup); possibly copying into the region |
| User/kernel crossings | Every `send` and `recv` is a system call | Only during setup/teardown |
| Cost of one request-response | 4 user/kernel crossings and 4 data copies | Mapping is a one-time cost; after that, no system calls or kernel copies per operation (application copies into or out of the region may remain) |
| Cost structure | Per-operation, recurring, scales with data size | Large but fixed, amortized over the channel's lifetime |

Message passing pays a recurring per-message tax: data is copied from the sender into the kernel-managed channel, then from the channel into the receiver, with a user/kernel crossing each way. A full request-response cycle therefore costs four crossings and four copies. Shared memory pays a large but one-time mapping cost. That setup cost can be amortized across many operations, and for a large enough transfer it pays off even on a single request-response, because the time to copy a large payload through the kernel exceeds the fixed cost of establishing the mapping.

Windows exploits exactly this crossover with **Local Procedure Calls (LPC)**: payloads below a size threshold are copied through a port-like channel, while larger payloads are potentially copied once into a page-aligned area that is then mapped into the target's address space.

Lecture quiz: which performs better, message-passing IPC, shared memory IPC, or neither, it depends? **It depends.** Message passing pays repeated kernel copies and crossings on every exchange; shared memory pays for the kernel establishing valid mappings. Which is cheaper depends on how often the channel is used and how large the transfers are, as the cost paragraph after the table explains.

#### Message-based vs. shared-memory tradeoffs

**Message-based IPC**
- Pro: simplicity. The kernel manages the channel, the synchronization, and the data movement. The developer writes `send`/`recv` and little else.
- Pro: the OS can layer on useful semantics (message queues add message priorities and custom message scheduling; a socket can carry an entire protocol stack such as Transmission Control Protocol/Internet Protocol (TCP/IP), and the same API works across machines).
- Con: overhead. Every operation is a system call with a copy, so a request-response costs four crossings and four copies.
- Forms: pipes (byte stream, two endpoints, no message boundaries), message queues (OS understands discrete, possibly prioritized messages), sockets (`send`/`recv` through a kernel buffer, works within a host or across the network).

**Shared-memory IPC**
- Pro: low per-operation cost once established; the kernel is out of the data path, so no per-operation system calls or kernel copies.
- Con: the developer must now handle everything the kernel used to: synchronization (shared memory is concurrently accessible, so accesses must be coordinated to avoid races), the communication protocol, and management of the region (how many segments, how large, how to handle messages larger than a segment).
- Con: the setup (mapping) cost is high, so it pays off when amortized over many operations, or when a single transfer is large enough that copying it would cost more than mapping it.

Rule of thumb: prefer message passing for small, infrequent, or simple exchanges where developer simplicity dominates; prefer shared memory for large or high-frequency transfers where the per-operation copy cost of messaging would dominate and the mapping cost can be amortized.

### What are different ways you can implement synchronization between different processes (think what kind of options you had in Project 3).

Data placed in shared memory can be accessed concurrently by every attached process, so the same race conditions that arise among threads arise among processes, and the accesses must be synchronized. Whatever mechanism is chosen must provide two capabilities: coordinating *how many* processes access the region concurrently (the role a mutex plays) and signaling *when* data is ready to be consumed (the role condition variables and signals play). There are three practical options.

#### 1. POSIX threads (pthreads) mutexes and condition variables marked process-shared

The same pthreads mutexes and condition variables used among threads can synchronize processes, with two requirements:

- Initialize the synchronization variable with the `PTHREAD_PROCESS_SHARED` attribute (set `pshared` on the mutex/condition-variable attribute struct before initializing the primitive). Without this, the primitive is private to the creating process.
- The synchronization variable itself must live in the shared memory region. A mutex sitting in one process's private memory is invisible to the other process; it has to be placed inside the shared segment alongside the data it protects.

A typical layout casts the attached segment to a struct holding both the data buffer and the mutex (and any condition variables), so the lock and the data it guards travel together in shared memory.

Following the lecture's example, with `addr` from the SysV `shmat` call shown in the first P3L3 answer (the struct must fit in that 1KB segment):

```c
typedef struct {
    char data[512];                  // an array, not a pointer: pointers do not survive across address spaces
    pthread_mutex_t mutex;
} shm_data_struct_t;
shm_data_struct_t *shm = (shm_data_struct_t *)addr;
pthread_mutexattr_t attr;
pthread_mutexattr_init(&attr);
pthread_mutexattr_setpshared(&attr, PTHREAD_PROCESS_SHARED);
pthread_mutex_init(&shm->mutex, &attr);   // once, by one process; the mutex lives inside the segment
pthread_mutexattr_destroy(&attr);         // the attr struct is not needed after init
pthread_mutex_lock(&shm->mutex);
// ... use shm->data ...
pthread_mutex_unlock(&shm->mutex);
pthread_mutex_destroy(&shm->mutex);       // once, by one process, when no process uses it; before the segment is destroyed
```

Caveat: `PTHREAD_PROCESS_SHARED` is not supported on every platform, which motivates the OS-level alternatives below.

#### 2. Semaphores

Semaphores are an OS-supported synchronization construct well suited to IPC. A binary semaphore has two states, 0 and 1. A process arriving at a semaphore with value 1 decrements it to 0 and proceeds; this is equivalent to acquiring a lock. A process arriving at a value of 0 blocks. When the holder finishes with the shared state it increments (posts) the semaphore, releasing a waiting process. A binary semaphore thus behaves like a mutex across processes. SysV and POSIX both provide semaphore APIs, and the POSIX semaphore has a `pshared` flag indicating whether it is shared across processes.

A POSIX semaphore used as a lock across processes, placed in the mapped region like the mutex above:

```c
typedef struct { sem_t sem; char data[512]; } shm_sem_t;
shm_sem_t *shm = (shm_sem_t *)addr;   // addr from shmat or mmap
sem_init(&shm->sem, 1, 1);            // once, by one process; pshared = 1: shared; value 1: binary
sem_wait(&shm->sem);                  // 1 -> 0 and proceed; at 0, block
// ... use shm->data ...
sem_post(&shm->sem);                  // 0 -> 1, releasing one waiter
sem_destroy(&shm->sem);               // once, when no process uses it any more
// Threads of one process: sem_init(&s, 0, 1) is the mutex equivalent (pshared = 0);
// sem_init(&s, 0, 5) admits five threads at a time, the lecture's producer example.
```

#### 3. Message queues to coordinate shared-memory access

Message passing and shared memory can be combined: a message queue coordinates access to a shared region. For example, process A writes data into shared memory and sends a "ready" message into the queue; process B receives the message, reads the data, and sends an "ok" message back. (Project-style example, not from the lecture: in a client-server shape, a client sends a request message asking the server to place a response in shared memory, then waits on a semaphore associated with that region, which the server posts after writing its response.) This combination uses the simplicity of message passing for signaling while keeping the bulk data transfer in shared memory.

On Linux the SysV message queue calls are `msgget` (obtain a queue id), `msgsnd` (send), `msgrcv` (receive), and `msgctl` (control), mirroring the shape of the SysV shared memory API.

The "ready" exchange from the example above, with the key agreed through `ftok` as for a segment:

```c
struct ready_msg { long mtype; char mtext[64]; } msg = { .mtype = 1 };
key_t key = ftok(argv[0], 121);  // same key only if A and B resolve argv[0] to the same file; a fixed absolute path is safer
if (key == -1) { return 1; }
int qid = msgget(key, IPC_CREAT | 0666);
if (qid == -1) { return 1; }
// process A, after writing the shared region:
strcpy(msg.mtext, "ready");
msgsnd(qid, &msg, sizeof(msg.mtext), 0);       // size counts mtext only, not mtype
// process B: blocks until a message of type 1 arrives
msgrcv(qid, &msg, sizeof(msg.mtext), 1, 0);
// B replies with its own type, so neither process takes a message meant for the other:
msg.mtype = 2; strcpy(msg.mtext, "ok");
msgsnd(qid, &msg, sizeof(msg.mtext), 0);
// process A: waits for type 2 only
msgrcv(qid, &msg, sizeof(msg.mtext), 2, 0);
// process A, the last receiver, destroys the queue; removal is immediate, so B must not do it:
msgctl(qid, IPC_RMID, NULL);
```

The POSIX message queue API names the queue like `shm_open` does, and each message carries a priority instead of a type:

```c
mqd_t mq = mq_open("/myq", O_CREAT | O_RDWR, 0666, NULL);  // NULL attr: default size limits
if (mq == (mqd_t)-1) { return 1; }
// no type selector: a reply from B needs a second queue
// process A:
mq_send(mq, "ready", 6, 5);                    // priority 5; higher priorities are delivered first
// process B:
struct mq_attr a;
mq_getattr(mq, &a);
char *buf = malloc(a.mq_msgsize);              // mq_receive fails unless the buffer is at least mq_msgsize
unsigned int prio;
mq_receive(mq, buf, a.mq_msgsize, &prio);      // blocks; returns the oldest message of the highest priority
free(buf);
mq_close(mq);                                  // drops only this process's descriptor
mq_unlink("/myq");                             // removes the queue; one process does this
```

## P3L4

### To implement a synchronization mechanism, at the lowest level you need to rely on a hardware atomic instruction. Why? What are some examples?

#### Why an atomic is required

A lock operation must *check* whether the lock is free and, if it is, *set* it to busy. Expressed in ordinary instructions this is a read-modify-write sequence that spans multiple CPU cycles:

```c
spinlock_lock(lock) {
    while (lock == busy)
        ; // spin
    lock = busy;   // check and set are separate steps
}
```

The check and the set are distinct operations separated in time. Between a thread observing that the lock is free and that thread writing busy, another thread can run, observe the same free value, and also proceed. Two threads then believe they hold the lock, which defeats mutual exclusion. The problem is that the check and the set are not performed as an indivisible unit.

The fix is a hardware instruction that performs the check and the set as one indivisible step. The hardware guarantees two things for such an instruction:

- **Atomicity**: the operation happens completely or not at all; no other operation can interleave between its read and its write.
- **Mutual exclusion at the hardware level**: cores cannot execute the atomic on the same location in parallel. Concurrent attempts are serialized by the memory system and performed one at a time.

With an atomic the lock becomes correct:

```c
spinlock_lock(lock) {
    while (test_and_set(lock) == busy)
        ; // spin
}
```

The first arriving thread calls `test_and_set` on a lock whose value is 0; the instruction atomically sets it to 1 (busy) and returns the old value 0, so that thread proceeds. Every later thread calls `test_and_set`, sees it already set, has 1 returned, and spins. Only one thread can win because only one atomic executes against the location at a time.

#### Examples

- `test_and_set`: atomically read the old value and set the location to 1 (or busy). The most widely available atomic.
- `read_and_increment` (fetch-and-increment): atomically read the current value and increment it; the queueing lock relies on this to hand out tickets.
- `compare_and_swap`: atomically compare the location against an expected value and, only if equal, write a new value.

Their semantics written as C, where the hardware runs each function body as one indivisible operation:

```c
int test_and_set(int *value) {          // returns the old value, leaves *value = 1
    int old = *value;
    *value = 1;
    return old;
}

int read_and_increment(int *value) {    // fetch-and-increment
    int old = *value;
    *value += 1;
    return old;
}

int compare_and_swap(int *addr, int expected, int newval) {
    int old = *addr;
    if (old == expected)
        *addr = newval;
    return old;                         // the swap happened iff old == expected
}
```

The lecture specifies `test_and_set`'s behavior directly and `read_and_increment`'s through the queueing lock (it returns the old `queuelast` as the ticket); the `compare_and_swap` body is the usual definition, and some platforms' `compare_and_swap` returns a success flag rather than the old value.

Which atomics a platform offers, and how efficiently each runs, varies by hardware. Software built on a specific atomic therefore has to be ported to use an atomic the target supports, and ideally the most efficient one available there.

### Why are spinlocks useful? Would you use a spinlock in every place where you're currently using a mutex?

#### Why spinlocks are useful

- **Simplicity**: a spinlock is one of the simplest synchronization primitives, both to implement and to reason about. A thread that fails to acquire simply loops, re-checking the lock until it becomes free or the thread is preempted.
- **Foundational**: precisely because they are simple, spinlocks serve as the building block for more complex synchronization constructs.
- **Low latency and low delay** (for the basic test-and-set spinlock): latency is the time to acquire a free lock, and a test-and-set spinlock acquires one with a single atomic. Delay is the time between a lock being released and a waiter acquiring it; a spinning thread notices the release almost immediately, so when the lock is freed the next contender picks it up with essentially no handoff delay. This matters when the critical section is short. More scalable variants trade some latency or delay for lower contention (see the Anderson answer below).

#### Would you replace every mutex with a spinlock?

No. The defining behavioral difference is what a waiter does when the lock is held:

| | Spinlock | Mutex |
|---|---|---|
| Behavior while waiting | Spins on the CPU, burning cycles re-checking the lock | Blocks and relinquishes the CPU to another thread |
| Cost of waiting | Wasted CPU cycles for the whole wait | Context-switch cost to block and later wake |
| Good when | Critical section is short; expected wait is less than the cost of blocking and resuming; or there is no other work for the CPU to do | Wait is long; the CPU could do useful work meanwhile |

A spinning thread does no useful work and prevents another runnable thread from using that core. If the critical section is long, the waiter wastes a large number of cycles that a blocking mutex would have handed to a thread that could make progress. So a spinlock is a good choice only when the expected wait is short enough that spinning costs less than the two context switches a block-and-resume would incur (or when the core has nothing else to run). A mutex, by yielding the CPU on contention, is the better choice when waits can be long. Replacing every mutex with a spinlock would waste CPU on exactly the long-held locks where blocking pays off.

#### Spin or block on a locked mutex?

- **Multiprocessor**: it depends. Spin if the mutex owner is currently running on another CPU and the critical section is short, so the expected wait is less than the cost of blocking and waking up (about two context switches). Block if the owner is not running (it cannot release the lock until it is rescheduled) or the critical section is long. A mutex that chooses between the two is an **adaptive mutex**; it records the current owner and some information about the critical-section length to make the choice. Blocking also pollutes the cache. (Lecture framing: the mutex also uses critical-section length; Paper, Eykholt et al.: Solaris's adaptive mutex spins only while the owner is running on a processor and does not use critical-section length; on a uniprocessor it always sleeps.)
- **Uniprocessor**: block. The owner cannot run while the waiter spins, so the lock cannot be released until the spinner is preempted, and spinning only burns the rest of its timeslice. Adaptive mutexes, and the table's "no other work for the CPU" case, only make sense on a multiprocessor, where the owner runs on another core.

### Do you understand why is it useful to have more powerful synchronization constructs, like reader-writer locks or monitors? What about them makes them more powerful than using spinlocks, or mutexes and condition variables?

The value of higher-level constructs is **expressiveness** and the **reduced opportunity for error** that comes with it. Mutexes and condition variables are low-level and correct but awkward and error-prone to use directly.

#### The limits of mutexes and condition variables

- **Limited expressive power**: mutexes and condition variables cannot easily express arbitrary synchronization conditions such as "many readers may proceed together, but a writer needs exclusive access." The readers/writer problem needed **helper variables** to express its invariants (number of active readers, whether a writer is present), and priority restrictions need helper variables too, because mutexes and condition variables lack the expressive power to represent them.
- **Easy to misuse**: it is easy to lock or unlock the wrong mutex, or to signal the wrong condition variable. These mistakes are not obviously wrong at the call site and compile fine. The programmer is responsible for every lock, unlock, wait, and signal, and every one is a chance to introduce a bug.

#### Why reader/writer locks are more powerful

A reader/writer lock (also called a shared/exclusive lock) lets the developer declare only the *kind* of access intended, read or write, and the lock enforces the correct policy behind the scenes: readers share concurrently, writers get exclusive access. The developer no longer hand-builds and hand-maintains helper variables, so the application semantics are expressed directly in higher-level code with less room for error.

The Linux kernel API from the lecture, where the call itself names the kind of access:

```c
rwlock_t lock;
rwlock_init(&lock);

read_lock(&lock);       // shared: other readers may hold it at the same time
// ... read the shared data ...
read_unlock(&lock);

write_lock(&lock);      // exclusive: spins until no reader or writer holds it
// ... modify the shared data ...
write_unlock(&lock);
```

(Semantics vary across implementations: whether a recursively acquired read lock is released all at once or one level at a time; whether a reader may upgrade to a writer in place or must release and re-contend; and whether an arriving reader is admitted when a writer is already waiting, which couples lock state to thread priority and scheduling policy.)

#### Why monitors are more powerful

A monitor is a higher-level construct that bundles a shared resource, the entry procedures that access it, and any condition variables for waking waiters. The locking and checking happen automatically on entry to a procedure, and the unlocking and signaling happen automatically on exit, all hidden from the programmer. Because the explicit lock/unlock and wait/signal calls are no longer written by hand, the most error-prone step is removed. Historically monitors appeared in the Mesa runtime at the Xerox Palo Alto Research Center (PARC); Java provides them through per-object locks and `synchronized` methods, where the compiler inserts the locking and checking (the one operation still explicit in Java is `notify`).

#### The general point

Lower-level primitives force the programmer to encode high-level intent out of binary locks and manual signaling, which is both inexpressive and easy to get wrong. Constructs like reader/writer locks and monitors raise the level of abstraction so the intended synchronization policy is stated directly and the mechanical, bug-prone bookkeeping is handled by the construct. Other examples in the same spirit: serializers (hide explicit signaling and make priorities easy to express), path expressions (specify a regular expression describing legal operation interleavings), barriers and rendezvous points (block until n threads arrive), and wait-free constructs such as read-copy-update (RCU) that avoid explicit locking altogether. All of them ultimately rest on hardware atomics.

### Can you work through the evolution of the spinlock implementations described in the Anderson paper, from basic test-and-set to the queuing lock? Do you understand what issue with an earlier implementation is addressed with a subsequent spinlock implementation?

The evolution is driven by three performance metrics, which trade off against one another:

- **Latency**: time to acquire a free lock. Best case is a single atomic.
- **Delay (waiting time)**: time between a lock being released and a waiter acquiring it.
- **Contention**: traffic generated on the shared bus or interconnect by the atomic memory references and the resulting cache-coherence traffic. Contention slows every CPU's memory access and, worst of all, slows the acquisition and release of the lock itself.

Background that drives the contention behavior: atomic instructions bypass the cache and go to the memory controller, and executing an atomic triggers cache-coherence traffic (invalidate or update) across all cached copies of the location regardless of whether the value changed. Under write-invalidate coherence, that means every atomic forces other spinners to miss and re-fetch. (Lecture framing: atomics "always bypass the cache"; Paper, Anderson: a teaching simplification, because real implementations cooperate with the cache, for example taking the dirty value from the holding cache under write-back invalidation; what is genuinely unavoidable is the arbitration and the coherence traffic, with the invalidation happening before the instruction executes even if the value does not change.)

Each stage below fixes a specific flaw in the previous one.

#### Stage 1: Test-and-set

```c
spinlock_lock(lock) {
    while (test_and_set(lock) == busy)
        ; // spin directly on the atomic
}
```

Every spin iteration executes the atomic.

- **Latency**: optimal. A single atomic acquires a free lock; nothing can beat it.
- **Delay**: good. The thread spins directly on the atomic, so the very next instruction after the lock is freed detects it and acquires it.
- **Contention**: poor. Because every spinning processor issues an atomic on every iteration, and atomics bypass the cache and go to memory, the processors continuously hammer the memory module and the shared bus, delaying all other CPUs. (Paper, Anderson: the holder must itself contend with the spinners for exclusive access just to release the lock, so even the release is delayed behind doomed atomics.)

**Problem to fix**: the constant stream of atomics from every spinner saturates the interconnect.

#### Stage 2: Test-and-test-and-set ("spin on read" / spin on cached value)

```c
spinlock_lock(lock) {
    while (lock == busy || test_and_set(lock) == busy)
        ; // first test reads the cached value; atomic only when it looks free
}
```

The idea is to separate the *test* from the atomic. (Paper, Anderson: the spin-on-read idea is credited to Segall and Rudolph, who call it spinning on test-and-test-and-set.) The first clause reads the lock's cached copy; with short-circuit evaluation the atomic (`test_and_set`) runs only when the cached read shows the lock free. While the lock stays busy, spinners loop on their local caches without touching memory.

- **Latency and delay**: slightly worse than pure test-and-set, because of the extra read step.
- **Contention**: it depends on the coherence strategy.
  - Non-cache-coherent (NCC) architecture: no improvement; every reference goes to memory anyway.
  - Write-update coherence: improved, since spinners read updated cached values; but the moment the lock is freed, all processors see it free at once and all rush to atomic simultaneously.
  - Write-invalidate coherence: still bad. Executing one atomic invalidates every cached copy even if the value did not change, forcing every other spinner to miss and go to memory to re-read; so each atomic from any processor cascades into misses on all the others.

**Problem to fix**: everyone sees the release at the same instant and stampedes the atomic (the "all rush at once" / thundering-herd behavior), and under write-invalidate the cascade of invalidations and re-reads is severe. (Lecture framing: the lecture describes what happens on release, not a steady state; Paper, Anderson: the sharper claim is a *transient* one, a "quiesce" period after each release during which some processors have pending read misses and others have pending doomed test-and-sets, each failing test-and-set re-invalidating every copy. For a *short* critical section this transient dominates, so spin-on-read "has almost as much effect on busy processors as spinning directly on a test-and-set"; the paper measured time-to-quiesce growing linearly with the number of spinners.)

#### Stage 3: Delay-based locks

Introduce a delay so that not every spinner attempts the atomic at the same moment, directly attacking the stampede.

**Delay after noticing the lock is free:**

```c
spinlock_lock(lock) {
    while (true) {
        while (lock == busy) ;      // spin on cached value
        delay();                     // back off before trying the atomic
        if (lock == busy) continue;  // someone else took it; keep spinning
        if (test_and_set(lock) == free) break;
    }
}
```

When a spinner sees the lock free, it waits before attempting the atomic. By the time its delay expires another thread may already have taken the lock, so the spinner re-checks the cached value and only issues the atomic if the lock still looks free. Fewer processors issue doomed atomics.

- **Latency**: okay. Still a reference to bring the lock into cache plus the atomic, comparable to before.
- **Delay**: worse. A thread that sees the lock free must wait before acquiring; if there is no contention, that wait is pure waste.
- **Contention**: much improved, because the atomics are spread out in time rather than fired simultaneously.

**Delay after every reference** (the alternative placement): delay on every spin iteration, not only when the lock looks free.
- Benefit: works even on NCC architectures, where every reference goes to memory regardless, by cutting how often a spinner references memory.
- Cost: hurts delay even more, since the thread delays on every reference.

**Choosing the delay:**
- **Static delay**: fixed information, for example the CPU ID, combined with the length of the critical section, so one process delays one critical-section length, another two, and so on. Simple, and under heavy load it spreads atomics out well. But under light load it imposes pointless waits; a high-ID CPU may wait a long time even with no contention.
- **Dynamic delay**: each thread picks a random delay from a range that grows with *perceived* contention, estimated by counting failed `test_and_set` operations (more failures imply more contention). Adapts to actual load, so it avoids the unnecessary waits static delay suffers under light load. Combined with delaying after every reference, though, the delay also grows with the length of the critical section: while the holder is delayed or runs a long critical section, every spinner keeps failing its attempts and backing off further, so all their delays rise even though contention has not, and the scheme has to guard against this. (Lecture framing: the lecture does not mention that these schemes are borrowed from network arbitration; Paper, Anderson: models a lock as a carrier-sense multiple access (CSMA) network: statically assigned slots come from the Broadcast Recognizing Access Method (BRAM), static mean delays between references from Aloha, and dynamic delay from Ethernet's exponential backoff, which doubles a processor's mean delay on each collision, caps the mean delay at the number of processors, and restarts each visit at half the previous delay. The paper also warns the analogy is imperfect, because a network collision aborts all parties equally while a test-and-set "collision" still lets one processor win.)

**Problem to fix**: the delay trades contention for delay. It reduces wasted atomics but introduces artificial waiting time, and it still does nothing about the fundamental fact that, under invalidation, each release still forces every spinner to miss and re-read to learn the lock is free.

#### Stage 4: Queueing lock (Anderson's array lock)

Instead of letting all spinners share one lock variable and all see the release at once, give each waiter its *own* location to spin on, and have the releaser signal exactly one successor.

Structure:
- An array of flags with up to `n` entries, one per processor; each entry is either `has_lock` or `must_wait`.
- A pointer to the current holder's slot (value `has_lock`) and a `queuelast` pointer to the last slot in line.
- On arrival a thread atomically fetches a "ticket" (its position) and advances `queuelast`. Because several threads may arrive together, the increment of `queuelast` must be atomic, which requires `read_and_increment`.
- Each thread's flag entry acts as its private lock: it spins while its entry reads `must_wait`.
- To acquire, a thread waits until its own entry becomes `has_lock`.
- To release, the holder signals only its immediate successor: `flags[ticket + 1] = has_lock`.

```c
// init: flags[0] = has_lock; flags[1..n-1] = must_wait; queuelast = 0
spinlock_lock(flags, queuelast) {
    myplace = read_and_increment(queuelast);   // atomic: take a ticket
    while (flags[myplace mod n] == must_wait)
        ; // spin on my own private flag
    flags[myplace mod n] = must_wait;          // reset for reuse
}
spinlock_unlock(flags, myplace) {
    flags[(myplace + 1) mod n] = has_lock;     // tap only the next thread
}
```

(Lecture framing: the narration has the holder reset its own slot to `must_wait` on release, just before signaling the next one, while the lecture slide, like the code above, resets it right after acquiring; Paper, Anderson: the slot is reset inside the lock routine, right after the spin ends.) Either works.

- **Latency**: worst of the set. `read_and_increment` is a more complex atomic than `test_and_set` and costs more cycles, plus some extra per-acquire bookkeeping.
- **Delay**: good. The releaser directly signals the one next-in-line thread, which is already spinning on exactly that flag.
- **Contention**: best of all the designs. The atomic (`read_and_increment` on `queuelast`) executes once up front on arrival, not on every spin. Each thread spins on a *different* variable, so when the holder writes one successor's flag, only that one cache entry is affected; the other spinners' caches are not invalidated. The invalidation traffic for the atomic variable is unrelated to the flag each thread spins on.

Conditions for the contention win: the architecture must be cache coherent (otherwise spinning on a flag means remote references), and each flag must sit on its own cache line (otherwise writing one flag invalidates the whole line and disturbs every spinner sharing it).

Costs: it needs `read_and_increment`, which is less commonly available than `test_and_set`, and it uses `O(n)` space, one slot per processor, where every other lock needed a single location.

**Problem fixed**: the queueing lock eliminates both the stampede and the invalidation cascade that plagued test-and-test-and-set under write-invalidate. Only one thread is signaled per release, and private per-thread spin locations mean a release does not invalidate every waiter's cache line.

(Paper, Anderson: caveats the lecture leaves out. Queueing makes the *preemption* problem worse, because if any queued spinner is preempted, every thread behind it must wait when it reaches the front until it is rescheduled, which can force lock-step behavior for small, frequently accessed critical sections; and queueing makes it hard to wait on several locks at once, since a thread can be in only one queue. The design was devised independently by Graunke at Sequent. On the measurement platform, the Sequent Symmetry, which has an atomic increment but no read-and-increment that returns the old value, Anderson's own measured queueing lock had to protect its sequence number with a separate backoff lock.)

#### Summary table

| Lock | Latency | Delay | Contention | Fixes what / needs what |
|---|---|---|---|---|
| Test-and-set | Best | Good | Poor: every spinner issues an atomic every iteration | Baseline |
| Test-and-test-and-set | Slightly worse | Slightly worse | Varies; bad under write-invalidate | Stops spinning on the atomic; but all see release at once and invalidation cascades |
| Delay (after free / after each ref) | Okay | Worse (artificial wait) | Much improved | Spreads out atomics to kill the stampede; trades delay for contention; "after each ref" also works on NCC |
| Queueing (array lock) | Worst (needs read_and_increment) | Good (direct successor signal) | Best; most scalable | Per-thread private spin location kills the invalidation cascade and stampede; needs cache coherence, separate cache lines, O(n) space |

#### Worked comparison: exponential-backoff delay vs. test-and-test-and-set (write-invalidate)

The delay lock below is test-and-test-and-set with a dynamic (exponential backoff) `delay()` in the loop body:

```c
spinlock_lock(lock) {
    while (lock == busy || test_and_set(lock) == busy)
        delay();   // backoff grows with the number of failed attempts
}
```

| Metric | Delay lock vs. test-and-test-and-set | Why |
|---|---|---|
| Latency | Same | If the lock is free on arrival, the loop exits after the same cached read and one `test_and_set`; `delay()` never runs. |
| Delay | Worse | A waiter may be inside `delay()` when the lock is released, so it acquires the freed lock later. Backoff grows with failed attempts, so the penalty grows under contention. |
| Contention | Better | Under write-invalidate every release and every `test_and_set` invalidates all cached copies, and test-and-test-and-set spinners all miss and re-read (on the order of `N^2` references per release). Delaying waiters do not re-read or issue atomics while they wait, so fewer invalidations turn into memory traffic. |

Because `delay()` here runs on every failed iteration, including while the lock is still busy, this is the delay-after-each-reference placement, the one that hurts delay the most.

#### Empirical results (Sequent Symmetry, 20 processors, cache coherent with write-invalidate)

- Under **high load**: the queueing lock performs best and is the most scalable: as more processors and load are added it performs best. The lecture plots overhead against an ideal no-contention run, and plain test-and-set is left off the chart because it would be off the scale. Test-and-test-and-set performs worst, because write-invalidate forces on the order of `N^2` memory references to maintain coherence per release (on the order of `N` spinners each read-miss and then atomic, and each atomic re-invalidates all `N` copies). Among delay locks, static beats dynamic slightly (dynamic has randomness and more collisions), and delaying after each reference is slightly better than delaying after noticing the lock is free (that is, after each release).
- Under **light load**: test-and-test-and-set does well thanks to its low latency; dynamic delay beats static (static imposes needless large delays at low contention); the queueing lock does *worst*, because of its higher latency (complex atomic plus extra per-acquire work).

(Lecture framing: the headline result names the queueing lock as the winner under contention and stops there, and the `N^2` figure is the lecture's and the course quiz's accounting; Paper, Anderson: the paper's own conclusion names *two* joint winners: backoff and queueing both scale well, with backoff better under no contention, lower latency and simpler, and queueing better when there are waiting processors, because it parallelizes the handoff by doing the atomic's work before the lock is released. The paper states the same cascade in prose and notes that fixing any single cause still leaves bus activity growing linearly with the number of processors. The paper defines that overhead as elapsed time minus a simulated ideal spin-waiting time, and shows pure test-and-set only in its elapsed-time figure.)

## P3L5

### What are the steps in sending a command to a device (say packet, or file block)? What are the steps in receiving something from a device? What are the basic differences in using programmed I/O vs. DMA support?

#### The device interface

Every device exposes a small set of control registers that the CPU can read and write across the CPU/device interconnect (typically Peripheral Component Interconnect (PCI) Express on modern platforms, with legacy PCI and PCI Extended (PCI-X) for compatibility). These registers fall into three groups:

- **Command registers**: the CPU writes these to tell the device what to do.
- **Data registers**: used to move data into and out of the device.
- **Status registers**: the CPU reads these to learn what the device is doing.

Inside the device sits a microcontroller (the device's own CPU), on-device memory, and whatever device-specific logic the hardware needs (for example analog-to-digital conversion, or chips to interact with the physical network medium).

The CPU reaches these registers in one of two ways. Under **memory-mapped I/O**, the device registers appear at specific physical memory addresses; the integrated PCI controller recognizes accesses to that address range and routes them to the device. The range reserved for a device is set by its Base Address Registers (BARs), configured at boot per the PCI protocol. Alternatively x86 provides dedicated `in`/`out` instructions that name an **I/O port** and a value: the **I/O port model**.

#### Sending a command (the general path)

1. A user process issues a system call for the operation it wants (for example, send this packet, write this block).
2. The kernel runs the in-kernel stack for that device and does any preprocessing needed to turn the user's buffer into something the device expects (for example, forming a TCP/IP packet from a raw buffer).
3. The kernel invokes the appropriate **device driver**, the device-specific software component responsible for all access, management, and control of that device.
4. The driver configures the request on the device using programmed I/O (PIO) or direct memory access (DMA) (details below), writing commands into the command registers and arranging for the data to reach the device.
5. The device performs the actual request (the network interface card (NIC) puts the packet on the wire; the disk performs the block read).

The driver is responsible for making sure that commands and data are neither overwritten nor dropped before the device consumes them.

#### Receiving from a device (the reverse path)

Results and events traverse the same chain in reverse: device -> driver -> kernel -> user process. The device signals that it has something for the CPU by one of two mechanisms:

- **Interrupts**: the device raises an interrupt as soon as it has information, trapping into the kernel. This gives low latency to notice an event, but the interrupt handler costs CPU cycles (the steps of the handler itself, setting and resetting interrupt masks) and causes indirect costs such as cache pollution.
- **Polling**: the CPU reads the device's status registers at times of its choosing. This lets the OS pick a convenient moment (minimizing cache pollution), but adds delay between when the event occurs and when it is observed, and polling too often wastes CPU.

Which is better depends on the device and the goal: throughput versus latency, how complex the interrupt handler is, and the device's data rates.

#### OS bypass

The kernel does not have to sit on the data path at all. With **OS bypass**, the OS maps a device's registers directly into a user process at setup time and then gets out of the way. The process uses a **user-level driver** (a library, usually supplied by the manufacturer) to talk to the device directly, with no kernel involvement on the data path. The OS keeps coarse-grained control (enable/disable, permissions), and because the kernel no longer sits in the middle, the device itself must **demultiplex** incoming data to the right process.

#### PIO vs. DMA

| | PIO | DMA |
|---|---|---|
| Extra hardware | None; works with a plain PCI interconnect | Requires a DMA controller |
| Who moves the data | CPU writes every chunk into the data registers | DMA controller moves data between memory and device |
| CPU cost of a transfer | One command write plus one data-register write per chunk | One command write plus one DMA configuration step |
| Best for | Small transfers | Large transfers |
| Memory constraint | None | The buffer must be **pinned** (non-swappable) in physical memory for the whole transfer |

**Worked example (transmit a 1500-byte packet, 8-byte data registers):**

- PIO: 1 access to the command register, then ceil(1500 / 8) = 188 writes to the data register, for **189 CPU accesses**.
- DMA: 1 access to the command register, then **1 DMA configuration operation** that tells the controller the buffer address and size.

**PIO send steps (NIC):** (1) write a transmit command to the device's command register; (2) copy the packet into the device's data registers; (3) repeat step 2 until the whole packet has been sent. For N transfers of S bytes each through r-byte data registers:

```
CPU accesses = N * (1 + ceil(S / r))

worked example above: N = 1, S = 1500, r = 8  ->  189
```

DMA is not free: configuring the controller takes many more cycles than a single memory access. There is a crossover point. For a device that moves little data per operation (a keyboard sending one keystroke), PIO wins because one or two stores are cheaper than configuring the controller. For a NIC it depends on transfer size: if a packet is small enough to need fewer stores than the DMA configuration cost, PIO wins; past that size, DMA wins. The pinning requirement follows from the DMA controller having access only to physical memory, so the buffer cannot be swapped out mid-transfer.

### For block storage devices, do you understand the basic virtual file system stack, the purpose of the different entities? Do you understand the relationship between the various data structures (block sizes, addressing scheme, etc.) and the total size of the files or the file system that can be supported on a system?

#### The block device stack, top to bottom

- **File API (POSIX)**: user applications work with the *file* abstraction, not with blocks. A file is a logical storage unit mapping to physical storage. The standardized `open`/`read`/`write`/`close` interface means a filesystem can be swapped out without breaking applications.
- **Virtual filesystem (VFS)**: a layer that operating systems like Linux include, which hides which underlying filesystem is in use, so files on several devices, of several filesystem types, or even over a network, appear as one coherent tree. It defines the abstractions every underlying filesystem must implement.
- **Filesystem (for example ext2)**: receives read/write operations for a file, locates the file, checks access, and figures out which portion to touch.
- **Generic block layer**: provides a single, consistent block API from the OS to all block devices, masking the per-device API differences. The full device features remain reachable through the driver.
- **Device drivers**: the device-specific code that performs the actual block transfers via PIO/DMA.

#### The VFS abstractions and their purpose

| Abstraction | Purpose | Persisted? |
|---|---|---|
| **File** (via file descriptor) | The thing the VFS operates on; the file descriptor (fd) is an integer handed back on open | the file is |
| **inode** ("index node") | Holds the index of all data blocks for one file plus metadata (owner, permissions, size); lets a file's blocks be scattered across the disk | yes, in a block |
| **dentry** (directory entry) | Represents one path component during traversal (for `/users/ada`: one each for `/`, `/users`, `/users/ada`); cached in the **dentry cache** so repeat lookups skip re-reading directory files | no, memory only |
| **superblock** | Describes how the filesystem is laid out on the device (map of inodes, data blocks, free space); used for allocation and lookup | yes |

From the VFS perspective a directory is itself just a file whose contents name the files it holds and their inodes.

#### ext2 on disk

The first block of an ext2 partition is not used by Linux and is often used to boot the system. The rest is divided into **block groups** (whose size has no relation to the disk's physical geometry). Each block group holds a superblock (in the lecture's description, information about that block group: number of inodes, number of disk blocks, start of free blocks), a group descriptor (the location of the bitmaps, the free-inode count, the directory count, the last tracked so ext2 can balance directories across groups), bitmaps for quickly finding free inodes and blocks, the inodes (each a 128-byte structure describing exactly one file), and finally the data blocks.

#### Addressing math: how data structures bound file and filesystem size

The inode holds a fixed number of block pointers, so the inode size, the pointer size, and the block size together bound the maximum file size.

**Direct pointers only.** With a 128-byte inode holding 4-byte block pointers, the inode can hold at most 32 pointers. With 1 KB blocks:

```
32 pointers * 1 KB/block = 32 KB maximum file size
```

That is too restrictive, which motivates indirect pointers.

**Indirect pointers.** A pointer can instead point to a *block full of pointers*. With 1 KB blocks and 4-byte pointers there are 1024 / 4 = **256 pointers per block**:

- A **single indirect** pointer addresses 256 * 1 KB = **256 KB**.
- A **double indirect** pointer points to a block of single indirect pointers: 256 * 256 * 1 KB = **64 MB**.
- A **triple indirect** pointer points to a block of double indirect pointers: 256 * 256 * 256 * 1 KB = **16 GB**.

The lecture's inode max file size quiz combines these: 12 direct pointers plus one single, one double, and one triple indirect pointer. With 4-byte pointers and 1 KB blocks:

```
max file size = (12 + 256 + 256^2 + 256^3) * 1 KB  ~= 16 GB
```

Block size amplifies this disproportionately. Move to 8 KB blocks and each block holds 2048 pointers, giving:

```
max file size = (12 + 2048 + 2048^2 + 2048^3) * 8 KB  ~= 64 TB
```

An eightfold increase in block size raises the ceiling far more than eightfold, because the gain compounds through the indirect levels.

**General formula.** For an inode with N direct pointers plus one single, one double, and one triple indirect pointer:

```
PPB (pointers per block) = block size / pointer size
addressable blocks       = N + PPB + PPB^2 + PPB^3
max file size            = addressable blocks * block size
```

The triple-indirect term dominates (2^33 * 2^13 = 2^46 bytes for 8 KB blocks).

**4 KB blocks** (same layout: 12 direct pointers, 4-byte pointers): pointers per block (PPB) = 4096 / 4 = 1024.

```
max file size = (12 + 1024 + 1024^2 + 1024^3) * 4 KB
              = 48 KB + 4 MB + 4 GB + 4 TB  ~= 4 TB
```

The exact figure is 1,074,791,436 blocks * 4096 bytes = 4,402,345,721,856 bytes; the triple-indirect term is 1024^3 * 4 KB = 2^30 * 2^12 bytes = 2^42 bytes = 4 TB. Across block sizes: 1 KB gives about 16 GB, 4 KB about 4 TB, 8 KB about 64 TB.

**The tradeoff.** Indirect pointers keep the inode small while addressing large files, but they cost extra disk accesses. With no indirection, reading a block is at most two accesses (inode, then block). A double-indirect block costs four (inode, two levels of pointer blocks, then the data block). (Not stated in the lecture; by inference from the superblock's role as the map of all blocks:) the total filesystem size is bounded by how many blocks and inodes the superblock and bitmaps can address across all block groups.

### For the virtual file system stack, we mention several optimizations that can reduce the overheads associated with accessing the physical device. Do you understand how each of these optimizations changes how or how much we need to access the device?

The disk is the slow component, and moving the read/write head is a slow operation that these optimizations target. Each optimization attacks either *how many* times we touch the disk or *how far the head must travel*.

| Optimization | What it does | Effect on device access |
|---|---|---|
| **Buffer cache** | Keep blocks in main memory; serve reads and absorb writes there, flushing to disk only periodically (`fsync` forces it) | Cuts the *number* of disk accesses; the cost of one physical write is amortized across the many writes that hit the cache in between |
| **I/O scheduling** | Reorder queued requests so the head services them in a sweep instead of backtracking | Reduces *head movement* by turning random access into (closer to) sequential access. Example: head at position 15, requests for 25 then 17 arrive; the scheduler writes 17 on the way to 25 rather than overshooting and backtracking |
| **Prefetching** | On a request for block N, also read the next few logical blocks (nearby blocks of the same file) into the cache | Trades extra disk *bandwidth* now for fewer future accesses; relies on spatial locality so later reads become cache hits instead of disk trips. Example: read 17 also pulls in 18 and 19 |
| **Journaling** | Write a compact description of each update (block, offset, content) to a sequential log, then apply the logged writes to their real locations periodically | Turns many random writes into sequential log appends (less head movement), at the cost of a later write to the real location. Addresses the risk that data buffered in memory for the I/O scheduler is lost on a crash. ext3/ext4 use this |

Each one changes the device-access profile in a specific way: caching and prefetching reduce how *often* we go to disk (caching by reuse, prefetching by anticipation), I/O scheduling reduces how *expensive* each batch of accesses is by minimizing seeks, and journaling reduces random-write cost while adding durability. They compose: a block can be served from the buffer cache, and on a miss the scheduler and prefetcher together keep the resulting disk trip cheap.

## P3L6

### What is virtualization? What's the history behind it? What's hosted vs. bare-metal virtualization? What's paravirtualization, why is it useful?

#### What virtualization is

Virtualization lets multiple operating systems run concurrently on one physical platform, each under the illusion that it owns the underlying hardware (all or in part). Each OS plus its applications and virtual resources is a **virtual machine** (VM), also called a *guest* or *domain*. The coordination, allocation, and isolation are provided by the **virtual machine monitor** (VMM), also called the **hypervisor**.

The textbook definition is Popek and Goldberg's: a virtual machine is "an efficient, isolated duplicate of the real machine." The VMM has three responsibilities, which the lecture names **fidelity**, **performance**, and **safety/isolation**:

- *Fidelity*: the environment presented to the guest is essentially identical to a real machine (same CPU type, same device types); capacity may differ.
- *Performance*: guest code runs at worst with minor slowdown; the goal is near-native speed.
- *Safety/isolation*: the VMM is in complete control of the resources and keeps VMs from interfering with each other.

(Lecture framing: fidelity / performance / safety; Paper, Popek & Goldberg: names these *equivalence*, *efficiency*, and *resource control*, and defines them precisely. Equivalence means any program has an effect identical to running on the bare machine, with two allowed exceptions: timing differences and reduced resource availability. Efficiency means a statistically dominant subset of instructions executes directly on the real processor with no VMM intervention, which is what formally excludes pure emulators and interpreters from being VMMs. Resource control means a program cannot touch resources not allocated to it and, under certain circumstances, the VMM can regain control of allocated resources. The equivalence property is also what distinguishes a VMM from an ordinary time-sharing OS and from plain virtual memory.)

#### History

Virtualization began in the 1960s at IBM, when computing meant a few large mainframes shared by many users, and the goal was to run diverse workloads under different operating systems on one machine. It then lapsed: mainframes were not ubiquitous, commodity x86 hardware was cheap, and capable multitasking operating systems made it simpler to buy another box than to make several OSes coexist. (Paper, Rosenblum & Garfinkel: by the late 1980s VMMs were regarded as little more than a historical curiosity.) It returned when data centers grew large, servers sat underutilized (roughly 10 to 20 percent average utilization), admin headcount rose, and power and cooling costs climbed, until operating expenses dominated information technology (IT) budgets. Consolidating workloads onto fewer, better-managed machines brought those costs back down.

(Lecture framing: the "cheap hardware made it unnecessary, then data-center sprawl made it necessary again" arc; Paper, Rosenblum & Garfinkel: sharpens the irony: the very combination that killed VMMs, cheap hardware plus capable operating systems, is what later caused the problems VMMs solve, because cheap hardware proliferated underused machines and more capable operating systems grew "fragile and vulnerable," pushing admins to one-application-per-machine. It argues a VMM is going forward "less a vehicle for multitasking ... and more a solution for security and reliability." It also adds a different origin for the 1990s revival the lecture omits: Stanford researchers used VMs to make hard-to-program massively parallel machines look like existing platforms so they could reuse existing operating systems, and that project produced the people and ideas behind VMware.)

Benefits that follow: **consolidation** (fewer machines, less space, lower power), easier **migration** (OS and apps are decoupled from the box, so VMs are easy to clone, set up, and tear down), **availability/reliability** (spin a VM up elsewhere when a box is failing), fault and attack **containment**, a fertile ground for **OS research**, and affordable **legacy-OS** support.

#### Bare-metal vs. hosted

| | Bare-metal (type 1, hypervisor-based) | Hosted (type 2) |
|---|---|---|
| Where the VMM runs | Directly on the hardware | As a module inside a full host OS |
| Device drivers | A problem: the hypervisor must manage all devices, so a **service VM** (a privileged VM running a standard OS with full hardware access) typically runs the drivers (the lecture names Xen and VMware ESX for this model); VMware, with its market share, also makes vendors supply drivers usable by the hypervisor itself (the hypervisor-direct model), and its Linux-based control core, similar to Xen's dom0, has since been replaced by configuration through remote APIs | Reuses the host OS's existing drivers and services, so much less to build |
| Examples | Xen (privileged **dom0** runs the drivers, guest **domUs** run on top), VMware ESX | Kernel-based Virtual Machine (KVM) (built into Linux) plus the Quick Emulator (QEMU) running in *virtualizer* mode (it exposes the real x86 hardware, not a foreign platform, and intervenes only on critical instructions and I/O) |
| Tradeoff | Device non-uniformity is the main difficulty; closest to the hardware | Leverages the host, can run native apps alongside guests (paper adds: host-crossing overhead on every I/O) |

More products from the lecture quiz: VMware ESX, Citrix XenServer, and Microsoft Hyper-V are bare-metal (hypervisor-based); KVM, VMware Fusion, VirtualBox, and VMware Player are hosted. In KVM the host OS switches into a module that takes a hypervisor-like role, with the rest of the OS in a supporting role, like a privileged partition.

(Lecture framing: the hosted example is KVM/QEMU; Paper, Rosenblum & Garfinkel: uses VMware Workstation as the canonical hosted architecture (the term comes from the paper's reference, Sugerman et al.). Its I/O path is concrete: a guest disk read/write becomes a *host-OS file* read/write, and the guest display renders into a host window. The paper lists three advantages (the VMM installs like an ordinary application, it inherits the host's rich x86 driver support, and it reuses the host's scheduling and resource management) and two disadvantages: high I/O overhead because every request crosses into the host and traverses its layers, and the host OS's lack of resource-management support for performance isolation and service guarantees. Together they are why VMware's ESX Server dropped the host OS and runs on bare hardware.)

#### Paravirtualization and why it is useful

In paravirtualization the guest OS *knows* it is virtualized. Instead of issuing operations it knows will fail (or fail silently) on virtualized hardware, it makes explicit **hypercalls** to the hypervisor, which behave like system calls: the hypercall traps into the hypervisor, which performs the operation on the supplied data and returns control. This sidesteps the non-virtualizable-instruction problem (see the next question) and reduces the overheads of full virtualization (the guest makes hypercalls instead of issuing the problematic instructions, and can batch page-table updates into a single hypercall). The cost is that the guest OS must be modified, so it does not work for unmodified or legacy operating systems. The lecture attributes this approach to **Xen**.

Paravirtualization also simplifies memory virtualization. Because the guest knows it is virtualized, it no longer needs to see a contiguous physical address space starting at 0, and it can explicitly register its page tables with the hypervisor. The hardware then uses that one table directly, instead of a guest page table plus a hypervisor shadow table as under full virtualization. The guest still has no write access to that table (otherwise it could corrupt another guest's memory), so every update traps to the hypervisor; the modified guest batches many updates into one hypercall to amortize the cost of the VM exit. On the device side, a paravirtualized guest can use the split-device model (see the device virtualization question), which removes the per-access emulation of the hypervisor-direct model.

(Lecture framing: Xen is the paravirtualization example; Paper, Rosenblum & Garfinkel: the canonical example is **Disco**, a VMM for the non-virtualizable Microprocessor without Interlocked Pipeline Stages (MIPS) architecture; the paper never mentions Xen. Disco replaced the MIPS equivalent of the troublesome instructions with accesses to a special memory location, which also removed the traps and improved performance. The paper frames paravirtualization generally as the VMM builder *redefining the VM interface*, replacing non-virtualizable instructions with efficient virtualizable equivalents, so most applications still run unmodified while the OS is ported. Its stated drawback is incompatibility: a ported OS, required vendor cooperation, no legacy OSes, no easy migration, which is why academic projects favored paravirtualization while a fully compatible commodity product, VMware, needed binary translation instead.)

### What were the problems with virtualizing x86? How does protection of x86 used to work and how does it work now? How were/are the virtualization problems on x86 fixed?

#### The core problem

Trap-and-emulate, the standard CPU-virtualization mechanism, depends on every instruction the VMM must mediate actually trapping when the guest runs it outside full privilege. On pre-2005 x86 that assumption failed. There were **17 instructions** that read or modified privileged machine state yet did *not* trap when issued from an unprivileged level. The guest OS, running de-privileged, would issue one, it would not trap, so the hypervisor never saw it and could not emulate the intended effect, and the failure was *silent*, so the guest assumed it had succeeded and carried on with wrong state.

The lecture's canonical example is interrupt enable/disable via the flags register. `POPF`/`PUSHF` manipulate the interrupt flag, but issued unprivileged they silently ignore the change to that flag. The hypervisor is never notified that the guest wanted to change interrupt status, and the guest never learns the change did not take effect.

(Lecture framing: "17 instructions that were privileged but did not trap"; Paper, Popek & Goldberg: under the paper's own definitions that phrasing is self-contradictory, because a privileged instruction is *defined* as one that traps in user mode. The accurate statement is that these 17 are **sensitive but not privileged**: they touch privileged state (sensitive) yet do not trap outside ring 0 (not privileged). They are exactly the instructions that violate Popek & Goldberg's subset condition. The 1974 paper predates x86 and contains no x86 instruction count; Popek & Goldberg's actual contribution is the theorem below. The number 17 comes from **Robin & Irvine**, USENIX Security 2000, who analyzed the roughly 250 Pentium instructions.)

(Paper, Popek & Goldberg: an instruction is **privileged** if it traps in user mode but not supervisor mode; **sensitive** if it is *control sensitive* (changes resources such as memory, or changes processor mode outside the memory-trap sequence) or *behavior sensitive* (its result depends on real-memory location or on processor mode); and **innocuous** otherwise. **Theorem 1** states that a VMM can be constructed for a conventional third-generation machine **if the set of sensitive instructions is a subset of the privileged instructions**, because then every instruction the VMM must mediate traps. Pre-2005 x86 violated this; the 17 sensitive-but-unprivileged instructions were the counterexamples.)

(Paper, Rosenblum & Garfinkel: gives the two concrete x86 examples behind the problem. First, `POPF` sets/clears the interrupt-disable flag but does not trap unprivileged; it silently drops the change. Second, unprivileged instructions can *read* privileged state: a guest can read the code-segment register to see the real current privilege level, and because the read does not trap, the VMM cannot patch the value, so the guest sees the physical privilege level instead of its virtual one.)

#### Protection: then and now

**Then.** x86 had a single mode with four **rings**, ring 0 most privileged (native OS), ring 3 least (applications). Virtualization software ran the hypervisor in ring 0 and de-privileged the guest OS into ring 1, with guest applications still in ring 3. The four requirements that force this arrangement: present a virtual CPU/memory/device interface to each guest; isolate guests from each other; keep the usual guest-OS-from-application protection inside a VM; and protect the VMM from the guest OSes. The last two together mean guest OS and VMM cannot share a protection level, so one faulty guest cannot take down the hypervisor.

**Now.** Recent x86 adds two **protection modes**, **root** and **non-root** (also called host and guest), and the four rings exist within each. The hypervisor runs in ring 0 of **root** mode; a guest VM runs in **non-root** mode with its OS back in ring 0 (of non-root) and its applications in ring 3. A guest privileged operation causes a **VMExit**, trapping to root mode and the hypervisor; when the hypervisor finishes it does a **VMEntry** back to non-root mode. The guest OS no longer has to be squeezed into ring 1.

#### The three fixes

**1. Binary translation (full virtualization, VMware).** Keep the guest *unmodified* by inspecting kernel instruction blocks at runtime, at a basic-block granularity (the lecture's examples are a loop or a function; strictly, a basic block is a straight-line run of instructions with one entry and one exit), before they execute. A block with none of the 17 instructions is marked safe and runs at hardware speed; a block containing one has that instruction rewritten into an alternate sequence that emulates the intended behavior. Overheads are reduced by caching translated fragments and only translating kernel code. This runs unmodified and legacy guests but adds translation latency.

(Paper, Rosenblum & Garfinkel: VMware runs only kernel code under the translator, translates each block into a similar block with the problematic instructions replaced, and caches it in a **trace cache** so a block is translated only on first execution. The output "looks much like" paravirtualized output, except changes are applied at first execution rather than to OS source. VMware's translator is simpler than cross-instruction set architecture (ISA) translators because source and target ISAs are nearly identical. Binary translation is also a *performance* optimization: by removing frequently-trapping privileged instructions it cuts trap overhead, which is especially high on deep-pipeline x86 CPUs; once the trace cache is warm, speed is nearly indistinguishable from direct execution.)

**2. Paravirtualization (Xen).** Modify the guest so it never issues the bad instructions, making explicit hypercalls instead. Lower overhead than binary translation, but requires guest modification, so no unmodified or legacy guests. (Paper, Rosenblum & Garfinkel: canonical example is Disco/MIPS, not Xen, as noted in the previous question.)

**3. Hardware virtualization (the eventual fix).** Around 2005 AMD (Pacifica) and Intel (Vanderpool) changed the chips so the 17 instructions trap and pass control to the hypervisor, and added the root/non-root modes above. Per-virtual CPU (vCPU) state lives in a hardware-walked control structure (**virtual machine control structure** (VMCS) on Intel, **virtual machine control block** (VMCB) on AMD) that specifies what traps. Memory structures were tagged with VM identifiers, enabling **extended page tables** and **tagged TLBs**, so a world switch no longer has to flush the previous VM's TLB entries, because the MMU matches both the virtual address and the VM identifier against each entry. I/O support was added (multiqueue devices, better interrupt routing). Intel brands these along three axes: **VT-x** (CPU: fix the instructions, extended page tables), **VT-d** (chipset: I/O routing, direct device access), and device-resident **IOV** (I/O virtualization) and **VMDq** (virtual machine device queues) support (DMA remapping, per-VM queues).

(Paper, Popek & Goldberg: forcing the 17 sensitive-but-unprivileged instructions to trap is exactly making x86 satisfy Theorem 1. Once they trap they join the privileged set, so the sensitive set becomes a subset of the privileged set, and the trap-and-emulate VMM the paper proves constructible can be built directly in hardware rather than worked around in software.)

(Paper, Rosenblum & Garfinkel: writing in 2005, predicted this. It noted Vanderpool and Pacifica had *announced* support that, rather than making existing modes virtualizable, adds a *new execution mode* so a VMM can use direct execution safely, cutting both the number and the cost of traps. It forecast that adequate hardware support would make a fully compatible VM abstraction outweigh the performance benefit of breaking compatibility, that is, outweigh paravirtualization.)

### How does device virtualization work? What a passthrough vs. a split-device model?

#### Why devices are the hard case

CPU and memory virtualization are eased by strong standardization at the **instruction set architecture** level: for a given ISA such as x86, the VMM supports one well-defined instruction set and ignores lower-level hardware differences. Devices have no such standardization. There is enormous diversity in device types and in the specifics and semantics of their interfaces, so there is no single virtual device interface to export. Virtualization solutions pick one of three models.

(Paper, Rosenblum & Garfinkel: frames this historically. Thirty years earlier IBM mainframes used a **channel**-based I/O architecture, with a separate channel processor that let the VMM export device access directly to the VM at very low overhead. The x86 world lost that, and its huge, diverse device collection makes a VMM I/O layer a large effort, while some devices (graphics, high-speed network) have severe performance needs. The paper's three concrete approaches only partly line up with the three models below: the hosted architecture routes I/O through the host OS's drivers (highest overhead, VMware Workstation); ESX borrows Linux drivers directly (the hypervisor-direct model, lower overhead, feasible because relatively few server I/O devices are certified for major x86 server machines); and VMware exports *optimized paravirtualized virtual devices* that match no real device and need a special guest driver, which is the split-device idea.)

#### The three models

| Model | How it works | Strengths | Weaknesses |
|---|---|---|---|
| **Passthrough** (VMM-bypass) | The VMM-level driver sets access permissions once (maps the device's registers into the guest), then steps aside; the guest's own driver drives the device directly | Lowest overhead; VMM out of the data path | Exclusive access makes **sharing** hard (VMM must keep reassigning the device, no concurrent access); the guest needs the *exact* device type present, which **re-couples** guest and hardware and makes migration hard again (device-resident state must be copied) |
| **Hypervisor-direct** | The VMM intercepts *every* device request, translates it to a generic I/O operation for that device family, and runs it down the hypervisor-resident I/O stack to the real driver. Lecture example: VMware ESX, viable because VMware's market share lets it require vendors to supply drivers for its hypervisor. | Guest stays decoupled from the hardware, so migration stays easy; device sharing works | Emulation adds **latency** on every access; the hypervisor must support *all* the drivers, inheriting their complexity |
| **Split device driver** | Two cooperating parts: a **front-end driver** in the guest VM and a **back-end driver** in the service VM (type 1) or host OS (type 2); the front end wraps guest device operations in special messages passed directly to the back-end component, which issues the real requests | Eliminates per-access emulation overhead; the centralized back end manages shared devices well | The front end must be modified, so this works **only for paravirtualized guests** |

#### Passthrough vs. split device, directly contrasted

- **Passthrough** gives the guest *direct, exclusive* control of a real device with no VMM in the path. That buys speed but costs the two things virtualization is supposed to provide: easy sharing (the device belongs to one VM at a time) and decoupling (the guest must contain the exact driver for the physical device, which breaks clean migration).
- **Split device** keeps the real driver in one place (the back end in the service VM or host) and puts only a thin, format-wrapping **front end** in each guest. That restores easy device sharing through the centralized back end and removes the per-access emulation cost of the hypervisor-direct model, at the price of requiring a modified (paravirtualized) guest. The back-end driver itself is usually unmodified, the same one a native OS would use.

The through-line: passthrough optimizes raw performance at the expense of sharing and portability; hypervisor-direct optimizes decoupling and sharing at the expense of per-access latency and hypervisor complexity; split device is the paravirtualized middle ground that recovers sharing and low overhead by splitting the driver across a trusted back end and a modified front end.

## P4L1

### What's the motivation for RPC? What are the various design points that have to be sorted out in implementing an RPC runtime (e.g., binding process, failure semantics, interface specification... )? What are some of the options and associated tradeoffs?

#### Motivation

Almost every client/server program repeats the same low-level plumbing: open a socket, bind/connect, serialize arguments into a contiguous buffer, send, wait, receive, deserialize, handle transport errors. Two different applications (a client fetching a file; a client shipping an image to a server for processing) differ only in the request name and the payload, yet both require nearly identical setup. RPC was motivated by the observation that this socket plumbing (creating and initializing sockets, allocating buffers, populating them with protocol information such as a "get file" directive and the buffer size, and explicitly copying data in and out) is repeated boilerplate. The goal is to let a programmer call a remote procedure as if it were local, so they can focus on what the service does rather than on the transport.

Concretely, RPC provides:

- A high-level interface for data movement and communication, so the developer writes `add(i, j)` instead of socket code.
- Built-in handling of common transport/communication errors, so each program does not re-implement error handling.
- Hiding of cross-machine differences (endianness, floating-point and negative-number representation, and so on) behind an agreed wire format.

(Paper, Birrell & Nelson: the stated primary aim is the same idea from the other direction: make distributed computation easy, because at the time building communicating programs was a task reserved for communication experts, and the communication mechanisms themselves were the main thing constraining distributed computing. The guiding principle is that remote-call semantics should be as close as possible to local-call semantics.)

#### Design points and tradeoffs

| Design point | Options | Tradeoffs |
|---|---|---|
| Binding / registry | Global distributed registry vs. per-machine registry (and points in between) | A global registry gives clients one well-known contact point, so the client need not know where the server runs (inferred: it then carries all lookup traffic and must stay available). A per-machine registry knows only the processes on its own machine: the client must already know the server's machine, and the registry only resolves the port. |
| Failure semantics | Return a catch-all error vs. attempt richer diagnosis; retry vs. do not retry | So many independent things can fail (lost request, lost reply, dead network link, crashed server machine, crashed server process, overloaded server) that the runtime usually cannot say which. A single catch-all failure is honest but uninformative; retrying can mask transient faults but changes the call's guarantee (see below). |
| Interface specification: interface definition language (IDL) | Language-agnostic (for example, eXternal Data Representation (XDR)) vs. language-specific (for example, Java Remote Method Invocation (RMI), which uses Java) | A language-specific IDL is natural if you already know that language and avoids learning a new notation. A language-agnostic IDL lets a C client talk to a server written in anything, at the cost of learning the IDL. |
| Call semantics | Synchronous blocking (standard) | Matches local procedure-call semantics, which is the whole point; the caller blocks until the result returns. The cost is that the caller is suspended for the full round trip. |
| Pointer arguments | Disallow pointers vs. serialize the pointed-to data | Either disallow pointers as arguments, or allow them and marshal the referenced data (not the pointer); the unmarshalling code hands the local procedure the address of the reconstructed data, so pointers are "passed" between client and server. |
| Transport protocol | TCP, User Datagram Protocol (UDP), others | RPC is meant to be more than a transport protocol: it should run over different transports and layer access control, authentication, and fault tolerance on top. |
| Type checking | Present | Catches wrong-type arguments and lets the runtime optimize interpretation of the raw byte stream, since the wire is otherwise just bytes. |

#### Call-semantics spectrum (the subtle one)

Because failures are ambiguous, the choice of what to do on timeout defines the delivery guarantee. The lecture itself stops at the catch-all error and SunRPC's configurable retry; the spectrum below comes from the paper and the Open Network Computing (ONC) RPC standard.

- **At-least-once**: blindly retransmit the whole call until a reply arrives. Fine for idempotent procedures, dangerous for non-idempotent ones (a transfer could run twice).
- **At-most-once**: remember a transaction/call identifier so the callee can discard duplicates; this gives some degree of at-most-once.
- **Exactly-once (on return)**: (Paper, Birrell & Nelson: the packet protocol pairs retransmission with call identifiers and a per-activity sequence number, so the callee discards duplicates. The guarantee: if the call returns to the user, the procedure was invoked exactly once; if an exception is reported instead, it was invoked either once or not at all, and the user is not told which, nor whether the fault was a crash or a communication problem.)

(Lecture framing: binding is presented as a choice between a distributed registry and a per-machine registry, with the per-machine registry as one extreme; Paper, Birrell & Nelson: the actual binding uses Grapevine, a replicated distributed database, binding an importer to an exporter by interface type and instance.) The per-machine registry is the SunRPC point in the space, not the paper's.

### What's specifically done in Sun RPC for these design points: you should easily understand this from your project?

SunRPC is the RPC package Sun built in the 1980s for the Network File System (NFS) on UNIX, now widely ported. Its concrete choices on each design point:

- **Binding / registry**: per-machine. SunRPC assumes the server machine is known up front. A registry daemon called **portmapper** runs on every machine (registered on both TCP and UDP at port 111). The server registers its service with the local portmapper on startup; the client must contact the portmapper on the target machine to obtain the port for the service it wants. `rpcinfo -p` lists the program id, version, protocol, port, and name of every service registered on a machine.
- **Interface specification**: language-agnostic. SunRPC uses **XDR** both to specify the interface and to specify the on-the-wire encoding of each data type. The interface lives in a `.x` file; `rpcgen -C <interface>.x` compiles it into `<interface>.h` (types and prototypes), `<interface>_svc.c` (server stub plus a `main` with the registration code), `<interface>_clnt.c` (client stub), and `<interface>_xdr.c` (marshaling/unmarshalling routines shared by both sides).
- **Failure semantics**: SunRPC exposes a set of error codes and tries to return a meaningful error as often as possible. It includes a retry mechanism for re-contacting a server after a timeout, and the number of retries is configurable. The default behavior retries a bounded (configurable) number of times. Blind retransmission gives only at-least-once semantics, unsafe for non-idempotent procedures over an unreliable transport, which is a different point on the spectrum from Birrell & Nelson's exactly-once-on-return design (described above). (The ONC RPC standard, Request for Comments (RFC) 1831, makes this explicit: over an unreliable transport a reply implies at-least-once, a remembered transaction id gives some degree of at-most-once, and only a reliable transport yields exactly-once.)
- **Pointers**: allowed. SunRPC serializes the pointed-to data, and the server-side unmarshalling code hands the local procedure the address of the reconstructed data.
- **Binding handle**: when the client binds via `clnt_create(host, prog, vers, proto)`, it receives a `CLIENT*` handle used on every subsequent call to track per-client RPC state, request status, errors, and authentication.
- **Threading**: `rpcgen` output is not thread-safe by default; `-M` makes the generated code thread-safe, and `-A` generates a multithreaded server on Solaris (on Linux the multithreading must be written by hand).

#### The square example in code

The lecture's `square.x`, with procedure number 1, version number 1 and program number `0x31230000` (rpcgen accepts only `/* */` comments in a `.x` file):

```c
struct square_in  { int arg1; };
struct square_out { int res1; };

program SQUARE_PROG {
    version SQUARE_VERS {
        square_out SQUARE_PROC(square_in) = 1;   /* procedure number */
    } = 1;                                       /* version number */
} = 0x31230000;                                  /* program (service) number */
```

Compiling it:

```bash
rpcgen -C square.x      # square.h, square_clnt.c, square_svc.c, square_xdr.c
rpcgen -C -M square.x   # same four files, thread-safe stub signatures
```

Client side with `rpcgen -C`, binding through `clnt_create` as in the binding-handle bullet:

```c
CLIENT *clnt = clnt_create(host, SQUARE_PROG, SQUARE_VERS, "tcp");
if (clnt == NULL) { return 1; }                // binding failed
square_in in = { .arg1 = 5 };
square_out *out = square_proc_1(&in, clnt);    // looks like a local call
// out == NULL means the RPC failed
if (out != NULL) { printf("%d\n", out->res1); }
clnt_destroy(clnt);
```

Server side with `rpcgen -C`; the developer writes only this function, and the generated `square_svc.c` calls it:

```c
square_out *square_proc_1_svc(square_in *in, struct svc_req *req) {
    static square_out out;           // static result storage: why code built without -M is not thread-safe
    out.res1 = in->arg1 * in->arg1;
    return &out;
}
```

With `rpcgen -C -M`, the thread-safe mode from the Threading bullet, the caller supplies the result, the stub returns the call status, and memory is released with `xdr_free` and `square_prog_1_freeresult`:

```c
// client
square_out out = {0};               // zeroed: XDR decoding allocates only into NULL pointers
if (square_proc_1(&in, &out, clnt) == RPC_SUCCESS) { printf("%d\n", out.res1); }
xdr_free((xdrproc_t)xdr_square_out, (char *)&out);   // frees anything XDR allocated inside out

// server
bool_t square_proc_1_svc(square_in *in, square_out *out, struct svc_req *req) {
    out->res1 = in->arg1 * in->arg1;     // write into the caller-supplied result
    return TRUE;
}
int square_prog_1_freeresult(SVCXPRT *transp, xdrproc_t xdr_result, caddr_t result) {
    xdr_free(xdr_result, result);        // the runtime calls this after sending the reply
    return 1;
}
```

### What's marshaling/unmarshalling? How does an RPC runtime serialize and deserialize complex variable size data structures? What's specifically done in Sun RPC/XDR?

#### Definitions

**Marshaling** is collecting arguments that live in scattered, non-contiguous locations in the caller's address space and packing them, together with a descriptor of which procedure to invoke, into a single contiguous buffer. It is needed because the transport layer (a socket) sends a contiguous byte stream, not a set of program variables.

**Unmarshalling** is the inverse on the receiving side: given the contiguous buffer plus knowledge of the target procedure and its argument types, extract the correct byte ranges and use them to allocate and initialize the corresponding data structures in the callee's address space.

Marshaling also encodes the data into an agreed format so the receiver can interpret it regardless of endianness or native representation. Both ends must agree on the convention in advance; otherwise the receiver cannot recover the structure. The marshaling and unmarshalling routines are not hand-written: an IDL compiler generates them from the interface specification, and the programmer links them in.

#### Serializing variable-size structures

A scalar like an `int` marshals trivially. A variable-size structure such as an array has more than one possible layout, and the two ends must agree on one:

- Write the length first, then the elements (length-prefixed), or
- Write the elements followed by a terminator (the convention strings use, where the null byte marks the end).

The receiver, knowing the convention, reads the length (or scans to the terminator), allocates the right amount of memory, and copies the remaining bytes in.

#### XDR specifics

- Base types include `char`, `byte`, `int`, `float`; `hyper` is a 64-bit integer; `quadruple` is a 128-bit float (the lecture calls it 120-bit; XDR per RFC 4506 and Sun/Oracle define it as 128 bits / 16 bytes). `const` compiles to a C `#define`. `opaque` is uninterpreted binary data, used for things like image bytes.
- **Fixed-length array**: `int data[80]`.
- **Variable-length array**: `int data<80>`. This compiles to a struct with two fields: an integer `len` holding the actual element count and a pointer `val` to the elements. The sender sets `len` and points `val` at the data; the receiver reads the first four bytes to learn `len`, allocates that much memory, and copies the rest of the stream in. (In-memory size of a full variable-length `int` array of max size 5 on a 32-bit machine: 4-byte `len` + 4-byte `val` pointer + five 4-byte ints = 28 bytes.)
- **Strings** are the exception: in memory they are ordinary null-terminated C strings, but on the wire they are encoded as a `len` plus `data` pair, like a variable-length array.
- **Wire encoding rules**: every item is encoded in a multiple of 4 bytes, so a 1-byte value takes 1 data byte plus 3 bytes of padding. The byte order on the wire is big endian regardless of either machine's endianness; integers are two's complement and floats are IEEE format.
- **Wire sizes** (excluding RPC and transport headers):

```
variable-length array of n 4-byte ints:  4 + 4n bytes   (length word, then the elements)
    full int data<5>:                     4 + 20 = 24 bytes on the wire (28 in memory: the wire form has no pointer)
variable-length string of length L:      4 + 4 * ceil(L / 4) bytes   (no null terminator on the wire)
    "hello":                              4 + 5 + 3 padding = 12 bytes on the wire (6 in memory: 5 chars + null)
```

#### Worked example: XDR type for an N-dimensional point

`get_coordinates()` returns the N-dimensional integer coordinates of a point. N varies, so the XDR interface declares a variable-length array, which `rpcgen` compiles into a length plus a pointer:

```c
struct coordinates {
    int  len;   /* number of coordinates: 3 for a 3D point */
    int *val;   /* points to the coordinate values {x, y, z} */
};
```

For a 3D point the sender sets `len = 3` and points `val` at an array of three ints. On a 32-bit machine that is 4 + 4 + 3 * 4 = 20 bytes in memory; on the wire XDR sends the 4-byte length followed by the three 4-byte integers, 4 + 12 = 16 bytes.

The `.x` declaration and what `rpcgen` actually emits; the real field names carry the declared name as a prefix (a struct member `int data<80>` would give `data_len` and `data_val`), so `len` and `val` above appear as `coordinates_len` (an unsigned `u_int`, still 4 bytes) and `coordinates_val`:

```c
typedef int coordinates<>;           /* in the .x file; <> means no maximum, <80> would cap it at 80 */

typedef struct {                     // in the generated .h file
    u_int coordinates_len;
    int  *coordinates_val;
} coordinates;
```

#### References

The reference paper for P4L1 is Birrell and Nelson, "Implementing Remote Procedure Calls" (Association for Computing Machinery (ACM) Transactions on Computer Systems (TOCS), 1984); the notes also point to chapter 48, Distributed Systems, of Operating Systems: Three Easy Pieces (OSTEP). (Paper, Birrell & Nelson: the stub generator is named Lupine.)

## P4L2

### What are some of the design options in implementing a distributed service? What are the tradeoffs associated with a stateless vs. stateful design? What are the tradeoffs (benefits and costs) associated with using techniques such as caching, replication, partitioning, in the implementation of a distributed service (think distributed file service).

#### Where the work happens: the two extremes

- **Upload/download**: the client downloads the whole file, modifies it locally, and uploads it back. Modifications are fast and local with no per-operation network cost, but the client must transfer the entire file even for small modifications, and the server loses all control and knowledge of the file while it is checked out.
- **True remote access**: the file stays on the server and every operation crosses the network. The server keeps full control and consistency is easy to maintain, but every operation (even repeated reads of a read-only file) pays a network cost, and the server saturates quickly, limiting scalability.

The practical compromise is to let clients cache blocks (and prefetch likely-next blocks). This cuts latency and server load, but forces clients to tell the server about modifications and to check whether cached blocks have been invalidated by others, which makes the server more complex and introduces non-UNIX sharing semantics the client must understand.

#### Stateless vs. stateful

| | Stateless | Stateful |
|---|---|---|
| Knows about clients/files/accesses | No | Yes (which files/blocks are open, by whom, read vs. write, who has cached what) |
| Request form | Every request self-contained (absolute offsets, all parameters) | Can use relative requests ("next kB of data") |
| Caching + consistency | Not possible (no state to drive coherence) | Supported, plus locking |
| Resource use | No CPU/memory for state | Runtime overhead to maintain state and run coherence protocols |
| Failure recovery | Trivial: just restart; clients reissue timed-out requests and get the same answers | Hard: state must be recovered, so the state must be checkpointed to be rebuilt |
| Bits on the wire | More per request (self-contained) | Fewer |

Stateless servers suit the two extreme models; any caching model needs a stateful server.

#### Caching, replication, partitioning

- **Caching** (client-side): lets repeated reads hit local memory/disk, lowering latency and server load. The cost is cache coherence: when one client writes a block another has cached, the system needs a mechanism (on-demand, periodic, or on-open; client- or server-driven) to propagate or invalidate. Coherence requires server state, so caching and statelessness are incompatible.
- **Replication**: every server holds all files. Requests load-balance across replicas, the system is highly available, and it is fault tolerant (a replica can fail with no loss of service). Costs: writes become complex (write synchronously to all replicas, or write one and asynchronously propagate), replicas can diverge and must be reconciled (for example, majority voting), and the system does not scale in capacity, since adding a machine does not let you store more files.
- **Partitioning**: each server holds a disjoint subset of files (by filename, by directory, which partitions the hierarchical namespace, or by other criteria). This scales in capacity (more machines means more files), and writes are simple because a file lives on exactly one machine. It also gives better availability than a single-server design, since each server holds fewer files and can respond to requests for them more quickly. Costs: when a partition fails its files are unavailable, load balancing must account for access skew, and a heavily-accessed file creates a hotspot.
- **Combination**: partition across one axis, then replicate each partition, to get scalability and availability together. The degree of replication can differ per partition: partitions of read-only files can be replicated more than partitions of files that are also written, and frequently accessed files can sit in smaller partitions, so that each machine receives roughly the same number of client requests.
- **Peers**: files are stored on and served from all machines, which blurs the line between clients and servers; every node is a peer responsible for maintaining files and providing the file system service.

Update semantics are a further axis: **session semantics** (write back on close, check for a newer version on open) are easy to reason about but poor for concurrent sharing and allow long staleness windows; **periodic updates** (client flushes periodically, server sends periodic invalidations) bound inconsistency in time. Other strategies are immutable files (never modify; create a new file) and transactions (batch updates applied atomically).

The baseline these relax is **UNIX semantics**: every write is immediately visible to every other process. A single node gets this for free because all processes share one buffer cache. A distributed file system (DFS) cannot guarantee it, because message latencies vary and there is no way to know how long to delay a read so that every write has reached the server; it accepts session or periodic semantics instead.

#### Worked example: replication vs. partitioning

Three servers, each able to hold 100 files:

| | Replicated | Partitioned |
|---|---|---|
| Total files stored | 100 (every server holds the same 100) | 100 * 3 = 300 |
| Files lost if one server fails | 0 / 100 = 0% | 100 / 300 = 33% |

In general, with M servers of F files each: replication stores F files and loses none on a single failure; partitioning stores F * M files and loses 1/M of them.

```
percentage lost = (files stored only on the failed server / total files) * 100
```

#### Worked example: sizing an image store

30 million users, 2,000 photos per user on average, 500 KB per photo on average, requests evenly distributed across all images.

```
3 * 10^7 users * 2 * 10^3 photos * 5 * 10^5 bytes = 3 * 10^16 bytes = 30 PB   (about 26.6 PiB)
```

- **Responsiveness: partitioning.** Full replication would put all 30 PB on every server, and adding servers would not add capacity. Partitioning spreads the images across servers, so requests for different images are served in parallel and capacity grows with the number of servers. Each partition can also be replicated if availability matters.
- **10 servers, one crashes**: with pure partitioning each server holds 1/10 of the images (3 PB). Requests are spread evenly over images, so **10%** of requests cannot be answered. If each partition were also replicated on a second server, none would fail.

### The Sprite caching paper motivates its design based on empirical data about how users access and share files. Do you understand how the empirical data translated in specific design decisions? Do you understand what type of data structures were needed at the servers' and at the clients' side to support the operation of the Sprite system (i.e., what kind of information did they need to keep track of, what kind of fields did they need to include for their per-file/per-client/per-server data structures).

Reference: Nelson, Welch, and Ousterhout, "Caching in the Sprite Network File System" (Symposium on Operating Systems Principles (SOSP) 1987 / ACM TOCS 1988). The "Nelson" here is Michael N. Nelson of the Sprite group, not Bruce Jay Nelson of the RPC paper.

#### The empirical data and what it drove

| Observation | Design decision |
|---|---|
| About one-third of accesses are writes (two-thirds reads) | Caching is worthwhile: 66% of operations can be improved; but write-through alone is insufficient to leverage the cache for writes. Use a delayed write-back policy. (Paper, Nelson et al.: a write-through cache cannot reduce disk or server traffic by more than two-thirds.) |
| 20-30% of new data deleted within 30 s; 50% within 5 min | Delayed write-back pays off: data deleted before it is written back never needs to be written at all. |
| 75% of files open < 0.5 s; 90% open < 10 s | Files close so quickly that write-on-close (session semantics for write-back) still carries too much overhead; reject it. (Paper, Nelson et al.: write-on-close would not significantly reduce traffic, and it would force the closing process to wait for the write-back.) |
| Concurrent write-sharing is rare | Optimize the consistency algorithm for the no-sharing case; disable caching entirely during concurrent write-sharing, since the cost is paid infrequently. |

Sprite's resulting policy: client caching (Paper, Nelson et al.: main-memory caches on both clients and servers); delayed write-back where every 30 seconds all dirty blocks not modified in the last 30 seconds are written back; every `open` goes to the server (so directories/names are not cached); and caching disabled for a file while it is concurrently write-shared, with all its accesses serialized at the server.

Why write back only blocks idle for 30 seconds: blocks modified recently are likely to be modified again, so writing them back now would send the same blocks to the server over and over. Because there is no write-back on `close`, a client can open, modify, and close a file several times before any of its data reaches the server, and a closed file can still have dirty blocks in that client's cache. This is why the server must collect those blocks from the last writer when another client opens the file.

(Lecture framing: the lecture presents these statistics as a study of Sprite's own production filesystem and derives the 30-second write-back interval from the 30-second deletion figure; Paper, Nelson et al.: the write %, open-duration, and deletion numbers come from an earlier trace of three time-shared VAX-11/780s running 4.2 Berkeley Software Distribution (BSD) UNIX, a trace the paper calls the "BSD study"; Sprite reused that trace rather than tracing Sprite itself, in its Section 5.3 simulation (Tables 1 and 2) and again in Section 7 to estimate per-user I/O rates for sizing a server. The one-third write figure is used as an upper bound ("write-through cannot reduce traffic by more than two-thirds"), not as a count of improvable operations. The 30-second interval is the UNIX convention (the 30-second sync interval), not a number tuned to the deletion statistic; the paper notes the trace actually argues for a longer delay and that it plans to experiment with longer intervals. And "concurrent write-sharing rare" is the paper's expectation about Sprite's own sharing used to justify optimizing for the no-sharing case, not a claim that the BSD trace measured sharing frequency; the paper's own sharing evidence is its Section 5.3 simulation, where of all write traffic 4041 blocks were written through for concurrent write-sharing and 6887 flushed for sequential write-sharing, and consistency accounted for about one-fourth of server traffic.)

#### Data structures

Per file, the **client** keeps:

- `cache` (overall cacheable yes/no for this file)
- the set of cached blocks
- a timer/timestamp per dirty block (to drive the 30-second write-back)
- a version number

Per file, the **server** keeps:

- the set of readers
- the current writer
- a version number
- (and, to enable/disable caching, a per-file `cacheable` flag)

How these are used:

- **Version numbers**: every `open` goes through the server, so the server and the client keep a version number per file to stay in sync. (Paper, Nelson et al.: this solves the first sequential-write-sharing problem, that the opener's own cache may be stale: the server increments the version each time the file is opened for writing; a client compares its stored version against the server's on open and flushes its cached copy if they differ.)
- **Writer tracking** (sequential write-sharing): when a new writer opens the file after the previous writer closed it, the server contacts the old writer to gather its dirty blocks (convenient, since the client tracks its dirty blocks), updates its writer field to the new writer, and the new writer can cache the file. (Paper, Nelson et al.: this is the separate second problem, that current data may still sit in the last writer's cache because the last writer need not have flushed on close; the server tells the last writer to flush its dirty blocks through before the opener reads.)
- **Concurrent write-sharing**: when another writer arrives while the current writer still has the file open, the server has the current writer write back all its dirty blocks and marks the file not cacheable (the per-file `cacheable` flag), disabling caching for everybody; all operations then go through the server. When a writer closes the file, the server sees it and makes the file cacheable again, so the remaining clients can resume caching. (Lecture framing: the trigger is illustrated with another writer opening the file while the current writer has it open (the lecture's "third writer"), and caching is re-enabled when a writer closes; Paper, Nelson et al.: concurrent write-sharing is a file open on several clients at once with at least one of them open for writing, so P2's read-only open in the t = 4 s example below counts, and so would a writer opening a file that other clients hold open for reading; on detecting it the server (1) tells the single writer, if any, to write back all dirty blocks (there can be at most one such writer), and (2) tells all clients currently holding the file open that it is no longer cacheable, so they drop its blocks and go to the server, giving single-timeshared-machine semantics. Clients that merely hold stale blocks but do not have the file open are not notified; they take consistency action at their next open. For simplicity Sprite does not re-enable caching for files that are already open, so the remaining writer would not resume caching until it closes and reopens the file; caching is re-enabled only for later opens.)

(Paper, Nelson et al.: Sprite provides *consistency* (every read returns the most recently written data) but not *synchronization* (it does not order concurrent applications' reads and writes sensibly); applications that care about order must use file locking. Consistency "simply eliminates the network issues and reduces the problem to what it was on time-sharing systems.")

#### Worked example: what does P2 read at t = 4 s?

File f initially holds "a". `write` appends. P1 and P2 run on different client machines of the same DFS.

| | t = 1 s | t = 2 s | t = 3 s | t = 4 s | t = 5 s |
|---|---|---|---|---|---|
| P1 | `open(f, 'w')` | `write(f, 'b')` | | | `close(f)` |
| P2 | | | `open(f, 'r')` | `read(f)` | |

| Semantics | P2 reads | Why |
|---|---|---|
| UNIX | "ab" | Every write is visible to all processes immediately. |
| NFS | "a" | NFS aims for session semantics: P1's changes are flushed to the server on `close` at 5 s, and `open` checks with the server. P2's `open` at 3 s gets the server's copy, "a". NFS's periodic checks (by default every 3 s for files, 30 s for directories) only ask the server whether the file changed, and the server still holds "a". |
| Sprite | "ab" | Every `open` goes to the server. P2 opens f while P1 is writing it, so the server contacts P1 and collects its dirty blocks before P2 reads, and P2 sees "ab". (Paper, Nelson et al.: an open while another client has the file open for writing is concurrent write-sharing, so the server also marks f uncacheable and P2's read is served by the server.) |

## P4L3

### When sharing state, what are the tradeoffs associated with the sharing granularity?

The granularity is the unit at which the distributed shared memory (DSM) layer tracks sharing and triggers coherence traffic. The tension is uniform: finer granularity gives precise sharing but generates coherence traffic too often to be affordable over a network; coarser granularity amortizes network cost over a larger unit but risks false sharing.

| Granularity | For | Against |
|---|---|---|
| Cache line | The shared memory multiprocessor (SMP) hardware unit | Far too fine for DSM: cache-line coherence traffic carried over the network is too expensive. |
| Variable | Meaningful to the programmer; could allow per-variable sharing semantics | Still too fine; many variables are only a few bytes long, so coherence overhead over the network stays too high. |
| Page | Natural to the OS (no language support needed); large enough to amortize remote-access cost | Must beware **false sharing**: two nodes writing different variables that happen to lie on the same page trigger coherence traffic that is logically unnecessary. |
| Object | No OS modification needed (the OS knows nothing about objects) | Requires a language runtime that understands which objects are local vs. remote, so it is not generalizable across languages. |

With a cooperating compiler, application objects can be laid out on separate pages so a page-based OS mechanism can be used without the language-runtime dependency.

(Paper, Protic et al.: the paper frames granularity as a two-sided tradeoff. Coarser blocks save directory storage and suit high-locality applications but raise the chance that different processors contend for the same block even when touching unrelated parts of it. It lists false sharing together with **thrashing** as the two adverse effects of coarse-grain, virtual-memory-based software DSM. Hardware DSM works at cache-line granularity, which minimizes false sharing and thrashing.)

### For distributed state management systems (think distributed shared memory) what are the basic mechanisms needed to maintain consistency, e.g., do you know why it is useful to use 'home nodes', why do we differentiate between a global index structure to find the home nodes and local index structures used by the home nodes to track information about the portion of the state they are responsible for.

Two things must be maintained:

1. **A requester must be able to find a recent copy of any datum.** Each page/address is assigned a **home node** (manager) responsible for it. Every node holds a replicated **global map** from page id to home node, so any node can immediately locate the home node and request the data, then cache it until a coherence message arrives.
2. **State changes must be broadcast to exactly the nodes that care.** The home node for a datum drives coherence when that datum changes. To do so it keeps a **local, per-page index** of which nodes have cached that page (Inferred: each request must identify the requesting node so the home node can record it). It contacts only those nodes, not everyone.

Why split global vs. local indices: a small global map (page/object id -> manager id) is replicated on every node, so any node can find the manager of any page. The per-page (local) metadata is partitioned across the system, so no single node holds all of it; each manager keeps the metadata only for its own pages.

A useful refinement is to distinguish the **home node** from an **owner node**. When a non-home node accesses a page repeatedly or exclusively, continually routing updates through the home node is expensive; ownership (the right to drive coherence and modify) can migrate to that node, and the home node's role narrows to tracking who the current owner is. The address itself is a (node id, page frame number) pair. Ownership changes are tracked by the home node; a global mapping table, where used, lets the manager itself change (for example after a failure or for rebalancing) without changing the identifier.

The home node's per-page metadata typically includes: which pages were accessed, and by whom (readers, writers), modification status, caching enabled/disabled, and lock status. Replicas can also be created deliberately for load balancing, hot spot avoidance, or reliability (for example triplicating state across the local machine, a nearby machine in the same rack, and a remote machine in another rack or potentially another datacenter).

How coherence actions are triggered once data is written:

- **Push** (proactive, eager, pessimistic): when data is written, invalidations are pushed to the nodes holding copies. It expects the worst, that the new value will be needed elsewhere right away.
- **Pull** (reactive, lazy, optimistic): a node asks the others whether state it caches has been modified, periodically or on demand when it accesses that state. It hopes the modification is not needed elsewhere soon, so modifications can accumulate before anyone pays for an invalidation or data movement.

When either one fires (after every write, or periodically) is set by the consistency model.

(Paper, Protic et al.: the paper's terms are manager, owner, and **copy set**, following the Li and Hudak algorithms. The copy set is exactly this per-page list of sites holding copies. Variants differ in where the copy set lives: the centralized-manager algorithm keeps it at the manager; the improved version lets it travel with the data to each new owner; the dynamic distributed manager tracks a *probable* owner and chases a chain, degrading only logarithmically under contention.)

### Do you have some ideas how would you go about implementing a distributed shared memory system?

The central requirement is to intervene on exactly the memory accesses that touch shared state, and stay out of the way for local, non-shared accesses. The lever is the **MMU**.

- **Detecting remote reads.** A reference to a remote address has no valid local page-table mapping, so the MMU faults and traps into the OS. The OS recognizes the address as remote, uses the global page-to-home-node map to find the home node (which knows the current owner), sends it a request, receives the data, caches it on the local node, and returns it to the faulting process. (Inferred: as with any page fault, the faulting instruction then re-executes against the now-valid mapping.)
- **Detecting writes to shared state.** When content is cached, the DSM layer **write-protects** those virtual addresses. A write traps into the OS, which passes control to the DSM layer to generate coherence messages to the nodes caching the page. (Inferred: a node that is not the owner would forward the write to the owner, and the owner applies it and drives the coherence messages.)
- **Dynamic engage/disengage.** Using faults means the DSM machinery is invoked only on shared-state access; purely local accesses proceed with no overhead.
- **Extra MMU information.** Dirty and accessed bits can be read to implement different consistency and replacement policies (for example, deciding what to write back or invalidate).

For an object-granularity DSM, the same ideas move into a language runtime: the runtime distinguishes local from remote objects and generates the request/coherence operations for remote ones, optionally leaning on the same OS/MMU services, or doing everything in software.

### What's a consistency model? What are the different guarantees that change in the different models we mentioned: strict, sequential, causal, weak... Can you work through a hypothetical execution example and determine whether the behavior is consistent with respect to a particular consistency model?

#### What a consistency model is

A consistency model is a guarantee the DSM (or any distributed-state) layer makes about how memory updates become visible, *contingent on the software following a certain set of rules*. It answers two questions: in what order are operations observed, and how recent is the value a reader sees. Stronger models are simpler to program against but cost more in latency and bandwidth; weaker models perform better but push synchronization effort onto the programmer.

Notation convention: `R(m1)X` means a read of location `m1` returns value `X`; `W(m1)X` means a write of value `X` to location `m1` (the lecture writes R_m1(x) and W_m1(x)). Locations are m1, m2, m3; letters and numbers after them are values.

#### The models

**Strict consistency.** Absolute ordering and immediate visibility: all nodes see all writes in the same order, immediately, as they are applied in real time. (The standard definition, from Tanenbaum: every read returns the value of the most recent write, with "most recent" fixed by absolute global time.) This requires instantaneous, globally-ordered visibility and is impossible in practice; even a single SMP gives no such guarantee across cores without extra synchronization, and in a distributed system latency, loss, and reordering rule it out. It is a theoretical ideal only.

**Sequential consistency.** Visibility need not be immediate. The observed order must correspond to *some* legal interleaving of the operations, subject to two rules: (1) operations issued by a single process appear in all observers in that process's issue order; (2) all processes observe the *same* single interleaving.

Example (two writers, two readers). P1 does `W(m1)X`; P2 does `W(m2)Y`. The two writes are unrelated (P2 computed Y without any reference to m1). A third process may legally observe `R(m1)X` then `R(m2)Y`, or `R(m1)0` then `R(m2)Y`; both are fine because each matches some possible ordering of the operations on a single shared memory. Same-process ordering: if P1 later does `W(m3)Z`, no process may see `Z` at m3 and only afterwards find out that `X` was written to m1. Agreement: if P3 sees one ordering of the updates, every other process must see the same ordering. If P3 sees m1 updated to X before m2 is updated to Y, while P4 sees m2 already updated to Y with m1 still 0, the two processes observe different orders of the same updates, which sequential consistency does not allow.

**Causal consistency.** Only *potentially causally related* writes must be seen in the same order by all processes; concurrent (causally unrelated) writes may be observed in different orders by different processes. A write that follows a read on the same process is treated as potentially dependent on the value read.

Example. P1 does `W(m1)X`. P2 does `R(m1)X` then `W(m2)Y` (so Y may depend on X). In the lecture's words, a causally consistent system forces a process to read `X` from `m1` before reading `Y` from `m2`. Precisely: once a process has read `Y` at `m2`, it must not afterwards read the old value 0 at `m1`; reading 0 at `m1` before it has seen `Y` is allowed (see "Causal, not allowed" below). If instead P1's `W(m1)X` and P2's `W(m2)Y` were concurrent with no intervening read linking them, observers may see them in either order. As with sequential consistency, writes from the same process are seen everywhere in issue order.

**Weak consistency.** Memory is guaranteed consistent only at explicit **synchronization points**. The layer exports a `sync` operation in addition to read and write. A process that has made updates calls sync (an **exit/release**) to push its updates out; a process that wants to see others' updates calls sync (an **entry/acquire**) to pull them in. A sync by the writer alone does not make its writes visible to a reader that has not itself synchronized. Both sides must participate: once P2 syncs, it is guaranteed to see every update that existed as of P1's sync.

Example. P1 does `W(m1)X` then `sync`. P2 at that moment is not guaranteed to see `X`, because P2 has not synchronized. After P2 performs its own `sync`, it is guaranteed to see `X` (and all other updates that preceded P1's sync).

Weak-consistency variants: one sync for all of the state; a sync per subset of the state (for example per page); or separate entry/acquire and exit/release operations as above. The benefit is that the DSM layer limits data movement and coherence operations to what the program asks for. The cost is that the layer must keep extra state to support the extra operations.

#### Worked timelines

Time runs left to right as seen by an outside observer; memory starts at 0. How to test an execution depends on the model. For sequential consistency, look for one ordering of all operations that keeps each process's issue order and gives every read the value it returned; it fails if no such ordering exists. Strict consistency is stronger: that ordering must be the real-time order, so every read returns the latest write in real time. For causal consistency, check each process separately: it must see causally related writes (including any two writes by one process) in that order, and it may see concurrent writes in any order, so different processes may see different orders. For weak consistency, check only the synchronization points: a process that has not synced is guaranteed nothing, and after a process syncs it must see every update that a writer made before a sync of the writer's that came earlier than this sync.

**Strict.**

```
time ->   t1        t2        t3        t4
P1:       W(m1)X
P2:                 W(m2)Y
P3:                           R(m1)X    R(m2)Y
```

Strictly consistent: each read returns the latest write in real time. Strict consistency requires exactly this. If P3 is close to P2 and far from P1, P1's write can arrive after P2's, and strict consistency still does not allow P3 to see X late, which is why latency, loss, and reordering make it impossible to guarantee.

**Sequential, allowed.**

```
time ->   t1        t2        t3                   t4
P1:       W(m1)X
P2:                 W(m2)Y
P3:                           R(m1)X or R(m1)0     R(m2)Y
```

Both outcomes are sequentially consistent. For `R(m1)0` the ordering is W(m2)Y, P3's R(m1)0, W(m1)X, P3's R(m2)Y.

**Sequential, not allowed.**

```
time ->   t1        t2        t3        t4
P1:       W(m1)X
P2:                 W(m2)Y
P3:                           R(m1)X    R(m2)0
P4:                           R(m2)Y    R(m1)0
```

P3 sees X while m2 is still 0, so for P3 the write to m1 came first. P4 sees Y while m1 is still 0, so for P4 the write to m2 came first. No single ordering satisfies both, so this is not sequentially consistent. It is causally consistent, because the two writes are concurrent.

The lecture's figure for this case has P3 reading `R(m1)X, R(m2)Y` and P4 reading `R(m1)0, R(m2)Y`. Taken literally, that execution does fit one ordering (P4's R(m1)0, W(m1)X, W(m2)Y, then the remaining reads), so it shows the violation only under the lecture's reading that P4 "sees m2 already updated to y while m1 is still 0". The timeline above shows the disagreement without that ambiguity.

**Causal, not allowed.**

```
time ->   t1        t2                    t3        t4
P1:       W(m1)X
P2:                 R(m1)X -> W(m2)Y
P4:                                       R(m2)Y    R(m1)0
```

P2 read X before writing Y, so Y may depend on X (for example Y computed from X), and W(m1)X must be seen before W(m2)Y everywhere. P4 sees Y and then still reads m1 = 0, which reverses that order: not causally consistent. The lecture's figure for this case has P4 reading `R(m1)0` first and `R(m2)Y` second. Taken literally, that order is causally consistent, because P4 reads m1 = 0 before it reads Y and never reads 0 at m1 after seeing Y (one legal order: P4's R(m1)0, W(m1)X, W(m2)Y, P4's R(m2)Y); it shows the violation only under the lecture's reading that P4 sees m2 updated to Y before m1 is updated to X. The timeline above shows that order directly.

**Weak.**

```
time ->   t1        t2      t3        t4      t5
P1:       W(m1)X    sync
P2:                         R(m1)0    sync    R(m1)X
```

Weakly consistent. P2's first read may return 0 even though it comes after P1's write and sync in real time, because P2 has not synchronized. After P2's sync, the read of m1 must return X.

#### Worked example: is this execution causally consistent?

All operations are on location m1, which starts at 0. Columns are successive time intervals.

| | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| P1 | W(m1)1 | R(m1)2 | W(m1)3 | | |
| P2 | W(m1)2 | R(m1)1 | W(m1)4 | R(m1)4 | R(m1)3 |
| P3 | | | | R(m1)3 | R(m1)2 |

**Causal relations.** W(m1)1 and W(m1)2 are concurrent. P1 read 2 before writing 3, so W(m1)2 -> W(m1)3; P2 read 1 before writing 4, so W(m1)1 -> W(m1)4. Program order adds W(m1)1 -> W(m1)3 and W(m1)2 -> W(m1)4. W(m1)3 and W(m1)4 are concurrent: neither writer read the other's value first.

**Per processor.**

- P1 sees 1, 2, 3: allowed (1 and 2 are concurrent; 2 comes before 3).
- P2 sees 2, 1, 4, 3: allowed (each concurrent pair may appear in either order, and 1 and 2 both come before 3 and 4).
- P3 sees 3, then 2: violates W(m1)2 -> W(m1)3. Once a processor has seen 3, it must not later see the older value 2.

**Answers.** P1 and P2 observe causally consistent reads. The execution is **not** causally consistent, because of P3. P2 reading 4 and then 3 is allowed, since those two writes are concurrent.

#### Which models come from where

(Paper, Protic et al.: of the four, only **sequential** and **weak** are in the paper's taxonomy (which runs sequential, processor, weak, release, lazy release, entry). **Strict** and **causal** are not in Protic.) The lecture takes strict and causal from the general distributed-systems literature (Tanenbaum). Precise points worth keeping straight:

- (Paper, Protic et al.: sequential consistency is stated as: all processors observe the same interleaving of the read/write sequences issued by individual processors.)
- (Paper, Protic et al.: the paper also defines **processor consistency**, which the lecture skips: all processors must see any one processor's writes in that processor's issue order, but need not agree on the interleaving of writes from *different* processors.)
- (Paper, Protic et al.: the paper's weak-consistency definition carries a guarantee the lecture leaves implicit: the synchronization accesses must themselves be sequentially consistent among one another.)
- (Paper, Protic et al.: the lecture's single acquire/release mechanism is, in the paper's finer taxonomy, **release consistency** (acquire gates later ordinary accesses; release waits for prior ordinary accesses). **Entry consistency** is a distinct, more aggressive model that additionally binds each shared variable to a specific synchronization variable, so an acquire propagates only the data that variable guards; the lecture's label "entry/acquire" does not fully capture it. **Lazy release** postpones propagation to the next relevant acquire and is contrasted with "eager" release.)

## P4L4

### When managing large-scale distributed systems and services, what are the pros and cons with adopting a homogeneous vs. a heterogeneous design?

Behind a front-end load balancer (a boss distributing to workers), the worker nodes can be organized two ways.

**Homogeneous.** Every node can perform any step of request processing for any request type. Data is replicated or distributed so that any node can reach any information it needs.

- Pros: the front-end is simple; it can hand requests out round-robin (optionally weighted by observed CPU load) with no knowledge of request content. Scaling is simple: add more of everything (processes, servers, storage) as traffic grows, with little thought about how to configure the additions; it still takes management time, and it does not go on forever.
- Cons: little benefit from caching or locality. A simple front-end keeps too little state to route by locality, so a given node sees a mix of unrelated work and its cache hit rate stays low.

**Heterogeneous.** Each node specializes in a subset of requests or processing steps (for example, eBay routing browse requests to one pool and bid/buy requests to another, or splitting by the alphabetical order of a requested filename).

- Pros: caching and locality pay off, because each node repeatedly works on similar data and computations, so useful data is more likely to be cached. Data need not be uniformly accessible everywhere.
- Cons: the front-end is more complex (it must parse requests to route them). Overall management is harder: scaling is no longer "add a node," because you must know *which* specialized pool is the bottleneck; idle nodes of the wrong type cannot absorb excess load; and workload shifts force a layout reconfiguration. This makes hotspots and long per-node backlogs easier to fall into.

The tradeoff is simplicity and easy scaling (homogeneous) versus locality and cache efficiency at the cost of routing and management complexity (heterogeneous).

### Do you understand the history and motivation behind cloud computing, and basic models of cloud offerings? Do you understand some of the enabling technologies that make cloud offerings broadly useful?

#### History and motivation

Amazon in the mid 2000s had an imbalanced workload: most traffic came during the US holiday shopping season (Thanksgiving to Christmas), so much hardware provisioned for that peak sat idle outside that window, or was used for other company tasks such as forecasting or other analytics. In 2006 Amazon opened its hardware to third-party workloads over web APIs, for a fee; this was the birth of Amazon Web Services (AWS) and Elastic Compute Cloud (EC2). The canonical illustration is **Animoto**, which turned photos into videos (a compute-heavy task) and rented EC2 instances instead of building a datacenter. When it launched to Facebook users in April 2008 it signed up 750,000 users in three days and scaled from about 50 instances on Monday to 400 on Tuesday to 3,400 by Friday, roughly two orders of magnitude in a week, which an owned-infrastructure approach could not have met.

The deeper motivation is older: John McCarthy in 1961 envisioned computing organized as a public utility, like the telephone system. Cloud computing aims to turn IT resources into a fungible utility you consume without caring which hardware serves you or where it sits. Summarized goals: on-demand elastic resources, fine-grained usage-based pricing, professional hosting/management, and API-based access, so that cost tracks demand instead of being fixed at peak-provisioning levels.

Limits on the vision: hardware dependencies cannot be fully masked even with virtualization; providers expose different APIs (API lock-in); putting core code and data with a provider raises privacy/security concerns; and geographic distance adds latency.

#### Service models (differ by who owns which layer of the stack)

| Model | Provider owns | Customer brings | Example |
|---|---|---|---|
| On-premises | nothing (you own it all) | everything | n/a |
| Infrastructure as a Service (IaaS) | physical hardware (and virtualization) | applications, data, runtime, middleware, and OS | Amazon EC2 |
| Platform as a Service (PaaS) | hardware + infrastructure + execution environment (OS, tools) | application and data | Google App Engine; early Windows Azure (.NET) |
| Software as a Service (SaaS) | application, data, infrastructure, hardware | nothing | Gmail |

IaaS typically gives virtualized, often multi-tenant resources rather than raw hardware, though single-tenant high-performance and graphics processing unit (GPU) instances exist.

Deployment models: **public** (provider-owned, rented by tenants), **private** (same entity owns infrastructure and software, using cloud techniques in-house), **hybrid** (private for the main load with public for failover/spikes or auxiliary tasks like load testing), and **community** (public cloud shared by a particular class of users).

#### Enabling technologies

- **Virtualization**: makes physical hardware into fungible resources that can be repurposed per workload.
- **Resource provisioning and scheduling**: enable dynamic provisioning and scheduling of infrastructure resources (for example, Mesos, Hadoop Yet Another Resource Negotiator (YARN)).
- **Big-data processing and storage**: process and store large amounts of data (for example, Hadoop MapReduce, Spark); append-only distributed filesystems and NoSQL databases, plus storing data across distributed memories instead of repeatedly accessing disk.
- **Isolation**: software to enable and configure software-defined slices of resources, so each customer gets its own software-defined data center.
- **Monitoring**: for the provider to run the datacenter and for customers to inspect their own applications (for example, Flume, CloudWatch, Log Insight).

### Do you understand what about the cloud scales make it practical? Do you understand what about the cloud scales make failures unavoidable?

#### Why scale makes the cloud practical

From the **provider's** side:

- **Law of large numbers.** Averaged across many clients whose peaks are shifted in time, aggregate resource demand is roughly constant. The provider can buy a fixed amount of hardware and serve many clients without any one client's peak consuming everything.
- **Economies of scale.** The fixed cost of hardware is amortized across many tenants sharing it; the more clients, the lower the per-client cost.

From the **client's** side:

- **Elasticity of resources and of cost.** Capacity scales (ideally instantaneously and automatically) with demand, so spending tracks usage. Animoto's two-orders-of-magnitude week is the example: owned infrastructure is either over-provisioned (paying for idle capacity) or maxed out (dropping requests and losing opportunity), whereas elastic capacity lets cost track demand, ideally in direct proportion.

For the cloud to deliver this it must provide **fungible** resources, dynamic resource management at very large scale (thousands and tens of thousands of nodes), performance isolation across multi-tenant environments, and guarantees on the privacy of client data and the security of the execution environment.

#### Why scale makes failure unavoidable

Failure probability rises with component count because each component fails independently. If a single component fails with probability `p`, the probability that at least one of `n` components fails is

```
P(at least one failure) = 1 - (1 - p)^n
```

Worked values: with `p = 0.03`, `n = 10` gives about 26%; `n = 100` gives about 95%. The arithmetic, and the same formula at `n = 10,000`:

```
n = 10:       1 - (0.97)^10    = 1 - 0.737   ~ 0.26
n = 100:      1 - (0.97)^100   = 1 - 0.0476  ~ 0.95
n = 10,000:   1 - (0.97)^10000 = 1 - e^(10000 * ln 0.97) = 1 - e^(-304.6) ~ 1 - 5 * 10^(-133) ~ 1
```

Real clouds have thousands to hundreds of thousands of components, so even with reliable hardware something is always failing. The system must therefore build in failure handling: timeouts for detection, restart and retry for recovery, and backup, replication, and checkpointing to limit loss.

P4L4 has no assigned paper; the material above is from the Datacenter Technologies lecture notes.
