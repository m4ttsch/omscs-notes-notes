---
id: operating-systems-final-exam-supplementary-questions
title: Final Exam Supplementary Questions
course: operating-systems
lecture: final-exam-supplementary-questions
---

# Final Exam Supplementary Questions

This document answers questions on lecture material that the official final exam review questions do not ask about, organized by lecture (P3L1 through P4L4). Read it alongside the Final Exam Review Questions document; it does not repeat what that document already answers. Answers are drawn from the lecture notes. Paper material appears only where the notes cite the paper and is marked `(Paper, <Author>: ...)`. Quizzes from the lectures are worked through with their answers.

## P3L1

### How does preemption change shortest job first and priority scheduling? Can you work through a preemptive priority scenario with staggered arrivals?

#### Preemptive shortest job first

Shortest job first (SJF) as first described assumes all tasks arrive together and none is interrupted once it starts. Drop both assumptions and the policy becomes preemptive: tasks arrive at different times, and the scheduler is invoked every time a task enters the runqueue. On each arrival it compares the new task's execution time with the remaining work of the task on the central processing unit (CPU) and preempts the running task if the newcomer is shorter. In the lecture's example, T2 (the long task) arrives first and runs alone; when the short tasks T1 and T3 arrive, T2 is preempted in their favor and resumes only after they finish. The policy still needs execution times, which in practice come from estimates.

#### Preemptive priority scheduling

Priority scheduling replaces execution time with a priority level. Priorities differ for good reasons: kernel-level tasks that manage critical system components usually outrank tasks that support user applications, and within one process the threads that handle user input may outrank threads doing background work for a long-running simulation.

The rule is that the highest-priority runnable task runs next. For that to hold, the scheduler must be able to preempt a lower-priority task the moment a higher-priority task enters the runqueue. It also needs each task's priority at hand, and two runqueue layouts provide it:

- one runqueue per priority level, which the scheduler empties in priority order;
- one ordered structure, such as the tree used for SJF, keyed on priority instead of execution time.

Priority can override length entirely. In the lecture's example T2 starts alone; when T3 (highest priority) and T1 (lowest) become ready, T2 is preempted, T3 runs to completion, then T2, then T1. T1 is short, but it does not start until the 11th second and completes at 12.

#### Worked example: preemptive scheduling quiz

Priority-based scheduling with preemption, priorities P3 < P2 < P1 (P1 is the highest). T3 arrives at time 0 and needs 4 s; T2 arrives at 3 and needs 4 s; T1 arrives at 5 and needs 3 s. Find the finishing times.

| Interval (s) | Running | Event | Work left after the interval |
|---|---|---|---|
| 0 to 3 | T3 | only task in the system | T3: 1 |
| 3 to 5 | T2 | T2 arrives and preempts T3 | T2: 2, T3: 1 |
| 5 to 8 | T1 | T1 arrives and preempts T2; runs 3 s | T1: 0 (finishes at 8) |
| 8 to 10 | T2 | highest remaining priority | T2: 0 (finishes at 10) |
| 10 to 11 | T3 | last task | T3: 0 (finishes at 11) |

**Answer:** T1 = 8 s, T2 = 10 s, T3 = 11 s. Each arrival outranks the running task, so each one preempts immediately, and the preempted tasks resume in priority order, not arrival order.

### What is starvation under priority scheduling, and how does priority aging prevent it? Why did the Linux O(1) scheduler's arrays count as aging, and why was starvation not the main reason it was replaced?

#### Starvation

Starvation happens when a low-priority task is essentially never scheduled because higher-priority tasks keep entering the system and taking precedence. Nothing is broken; the policy is doing exactly what it says, indefinitely.

#### Priority aging

Priority aging defends against starvation by making the priority the scheduler uses a function of two inputs: the task's actual priority and the time it has spent waiting in the runqueue. The longer a task waits, the higher its effective priority, so an old task is eventually promoted far enough to run within a reasonable time.

#### The O(1) arrays as an aging mechanism

Beyond the active and expired arrays' role in constant-time selection, the two arrays also age tasks. A high-priority task eventually consumes its timeslice and moves to the expired array. Once every high-priority task has done so, the only tasks left in the active array are the low-priority ones, and they get to run for their small timeslices. Low-priority tasks therefore cannot be shut out for longer than it takes the higher-priority tasks to exhaust their timeslices.

#### Worked example: Linux schedulers quiz

What was the main reason the Linux O(1) scheduler was replaced by the completely fair scheduler (CFS)?

| Option | Verdict | Why |
|---|---|---|
| Scheduling tasks under high load took an unpredictable amount of time | Incorrect | O(1) selects and enqueues in constant time regardless of load; that is where the name comes from. |
| Low-priority tasks could wait indefinitely and starve | Sort of correct, not the main reason | While higher-priority tasks kept arriving, low-priority tasks could wait an unpredictable time, possibly indefinitely. |
| Interactive tasks could wait unpredictable amounts of time to be scheduled | **Correct** | Workloads were becoming interactive and needed predictability, but a task moved to the expired array had to wait until every task in the active array used up its timeslice. |

**Answer:** the third option. The first fails on the scheduler's defining property; the second describes a real weakness, but the lecture attributes the replacement to jitter for interactive work.

### What is priority inversion, and how does temporarily boosting the mutex owner's priority fix it?

#### The scenario

Priority scheduling with preemption, priorities P3 < P2 < P1:

| Step | Event | Running |
|---|---|---|
| 1 | T3 is alone in the system and acquires a mutex | T3 |
| 2 | T2 arrives; it outranks T3, so T3 is preempted while still holding the mutex | T2 |
| 3 | T1 arrives and preempts T2 | T1 |
| 4 | T1 needs the mutex T3 holds; T1 goes on the mutex's wait queue | T2 |
| 5 | T2 finishes | T3 |
| 6 | T3 unlocks the mutex; T1 becomes runnable, preempts T3 and acquires the lock | T1 |

This is **priority inversion**: T1, the highest-priority task, ends up waiting on T3, the lowest. The tasks run in the order T2, T3, T1 when priorities say T1, T2, T3. T2 never touched the mutex, yet it effectively ran ahead of T1.

#### The fix: boost the owner

When T1 tries to acquire the mutex owned by T3, the system temporarily raises T3's priority to P1. T3 now outranks T2, so it is scheduled, finishes its critical section and releases the mutex. At release, T3's priority drops back to P3, and T1, the task with the actual highest priority, runs. T2 waits behind both, as its priority says it should.

#### Why the mutex records its owner

The boost needs to know whose priority to raise. That is why the mutex data structure keeps track of its current owner: when a high-priority task blocks on the lock, the owner field identifies the task to boost, and at unlock it identifies the task whose priority must be restored.

### What exactly is a timeslice, how does round robin work when tasks have priorities, and can you work through the 1 s versus 5 s timeslice examples with context-switch cost?

#### Timeslice definition

A timeslice (also called a time quantum) is the **maximum** amount of uninterrupted time a task can be given. A task can run for less than its timeslice in three ways:

- it waits on an input/output (I/O) operation;
- it synchronizes with another task, for example by blocking on a lock;
- a higher-priority task becomes runnable before the timeslice expires, and the lower-priority task is preempted.

Timeslices let tasks interleave, that is, timeshare the CPU. I/O-bound tasks give up the CPU often on their own, so for them the timeslice matters less. For CPU-bound tasks, timeslices are the only way to achieve timesharing.

#### Round robin with priorities

Plain round robin takes tasks from the front of the queue like first-come-first-serve (FCFS), except that a task may yield, for example on I/O, and rejoin the tail. Adding priorities requires preemption: when a higher-priority task arrives, the running lower-priority task is preempted. Among tasks of equal priority, the scheduler goes round robin between them until they complete. Timeslicing is a further step: instead of waiting for tasks to yield, the scheduler interrupts them after a fixed window so that all tasks are mixed in.

#### Worked example: two CPU-bound tasks, 1 s and 5 s timeslices

Two CPU-bound tasks of 10 s each; a context switch costs 0.1 s, paid each time the CPU changes tasks.

**1 s timeslice.** Twenty 1 s slices alternate T1, T2, T1, ..., with 19 switches.

```
total time   = 20 x 1 + 19 x 0.1        = 21.9 s
T1 finishes  = 19 x 1 + 18 x 0.1        = 20.8 s  (end of slice 19, T1's 10th)
T2 finishes  = 21.9 s
throughput   = 2 / 21.9                 = 0.091 tasks/s
avg wait     = (0 + 1.1) / 2            = 0.55 s
avg complete = (20.8 + 21.9) / 2        = 21.35 s
```

The 21.35 s completion time corrects the lecture graphic, which shows 20.85 s.

**5 s timeslice.** T1 runs 0 to 5, switch, T2 runs 5.1 to 10.1, switch, T1 runs 10.2 to 15.2 and finishes, switch, T2 runs 15.3 to 20.3 and finishes. That is 3 switches.

```
total time   = 20 + 3 x 0.1             = 20.3 s
throughput   = 2 / 20.3                 = 0.099 tasks/s
avg wait     = (0 + 5.1) / 2            = 2.55 s
avg complete = (15.2 + 20.3) / 2        = 17.75 s
```

The 2.55 s wait corrects the lecture graphic, which shows 3.05 s (course errata).

| Timeslice | Throughput (tasks/s) | Avg wait (s) | Avg completion (s) |
|---|---|---|---|
| 1 s | 0.091 | 0.55 | 21.35 |
| 5 s | 0.099 | 2.55 | 17.75 |

**Answer:** the shorter timeslice wins only on wait time; it pays 19 switches instead of 3, which lowers throughput and raises completion time.

#### Worked example: one CPU-bound and one I/O-bound task, 5 s timeslice

Same setup, but T1 is CPU-bound and T2 is I/O-bound (an I/O request after every 1 s of compute, 0.5 s per I/O). With a 1 s timeslice the numbers match the 1 s row of the table above, because each task still gives up the CPU after every second: T1 because its timeslice expires, T2 because it issues an I/O request.

With a 5 s timeslice:

| Interval (s) | CPU |
|---|---|
| 0 to 5 | T1, until its timeslice expires |
| 5 to 5.1 | switch |
| 5.1 to 6.1 | T2, until it issues its I/O |
| 6.1 to 6.2 | switch |
| 6.2 to 11.2 | T1, finishes |
| 11.2 to 11.3 | switch |
| 11.3 to 24.3 | T2 alone: its remaining 9 s of compute, with a 0.5 s I/O wait after each of the first eight 1 s bursts that nothing else can overlap |

The notes' text gives no figures for this case; the lecture graphic's table has values, which assume T2's I/O waits after T1 completes. Under the same switch rule (no switch is charged when T2 resumes after an idle I/O wait, because the CPU does not change tasks):

```
T2 finishes  = 11.3 + 9 + 8 x 0.5       = 24.3 s
throughput   = 2 / 24.3                 = 0.082 tasks/s
avg wait     = (0 + 5.1) / 2            = 2.55 s
avg complete = (11.2 + 24.3) / 2        = 17.75 s
```

Beyond the lower throughput and T2's 5.1 s wait (average 2.55 s instead of 0.55 s), one metric is misleading. Average completion falls, from 21.35 s to 17.75 s, because T1 finishes early, at about 11 s, while T2 finishes much later than before. The lower average comes from a large variance between the two tasks, not from any improvement for the I/O-bound task.

**Answer:** the long timeslice helps the CPU-bound task and hurts the I/O-bound one, and the average completion time hides that.

### How does the operating system schedule onto a multiprocessor? What are cache affinity, per-CPU runqueues with load balancing, and non-uniform memory access aware scheduling?

#### The hardware the scheduler targets

| Platform | Caches | Memory |
|---|---|---|
| Shared memory multiprocessor | Each CPU has private L1/L2 caches; the last-level cache (LLC) may or may not be shared among CPUs | Dynamic random-access memory (DRAM) shared by all CPUs |
| Multicore | Each CPU has several cores; each core has private L1/L2 caches, and the cores of a CPU share its LLC | Shared DRAM |

The operating system (OS) sees every CPU and every core as an entity it can schedule tasks onto.

#### Cache affinity

A task's performance depends heavily on how much of its execution state is in the CPU cache rather than in main memory. The scheduler therefore tries to keep caches hot by placing a task back on the CPU it last ran on. This is **cache affinity**.

#### Hierarchical scheduling: per-CPU runqueues and a load balancer

Cache affinity is achieved with a two-level design:

1. A **load-balancing component** divides tasks among the CPUs.
2. **Each CPU has its own scheduler and its own runqueue** and schedules tasks on that CPU only. A task stays in the same CPU's runqueue, so it keeps returning to the same cache.

The load balancer has two triggers:

- **Runqueue length:** it compares the lengths of the per-CPU runqueues so that no queue grows much longer than the others.
- **Idle CPUs:** when it detects that a CPU is idle, it moves some work from the other queues onto the idle CPU's queue.

#### Non-uniform memory access (NUMA) aware scheduling

A platform can also have several memory nodes, connected to the CPUs by an interconnect such as QuickPath Interconnect (QPI) on Intel platforms. Typically a memory node sits closer to one socket of processors, so those processors reach it faster than they reach a remote node. These are **NUMA** platforms. The scheduling rule is to keep a task on the CPU closest to the memory node that holds its state, which maximizes memory access speed. This is **NUMA-aware scheduling**.

### How does hyperthreading work at the hardware level, when does it pay to switch hardware threads, and what does the lecture's two-thread model assume?

#### The mechanism

An ordinary CPU has one set of registers, which describes one execution context; that is why the OS must context switch between threads. Hyperthreading gives the CPU **multiple sets of registers**, each describing the context of a separate thread. The hardware contexts share one CPU and one pipeline, so **only one of the threads executes at a given time**, but switching among them is fast because no register state has to be saved to or loaded from memory.

#### When switching pays: the 2x rule

Switching to another hardware thread makes sense when the time the current thread would spend idle is greater than the time of two context switches: one away from the thread and one back to it. A hardware context switch costs on the order of cycles, while a DRAM access costs on the order of hundreds of cycles, so a thread stalled on memory clears the bar easily. This is how hyperthreading hides memory access latency: while one thread waits on memory, another uses the pipeline.

#### The model's assumptions

Beyond one instruction per cycle per thread and a 4-cycle memory access, the lecture's co-scheduling model assumes:

| Assumption | Consequence |
|---|---|
| A hardware switch is instantaneous | Under the 2x rule, any memory stall is worth switching away from |
| The platform is simultaneous multithreading (SMT) with two hardware threads | Each core co-schedules exactly two threads |

Under these assumptions a 4-cycle memory wait always exceeds twice a switch cost of zero, so the scheduler's only question is which two threads to pair.

### Beyond the processor pipeline, what resources should a contention-aware scheduler consider, and how should it act on cache contention?

The principle from Fedorova's work generalizes past hardware multithreading: a scheduler should pick a set of tasks that will not contend for a shared resource, and the pipeline is only one such resource. The others the lecture names are:

- the hardware cache;
- the memory controller;
- an I/O device.

Load balancing alone does not achieve this: tasks spread evenly across CPUs can still fight over the same cache or memory controller.

Given that follow-on work found the cache, in particular the LLC, to be the main source of degradation, the practical scheduling rule is to track how each set of threads uses the cache and choose a mix of threads that does not cause contention on the LLC.

## P3L2

### Which memory management decisions does the hardware dictate, and which are left to the operating system? What do the permission bits in an x86 page table entry mean?

#### The hardware and software split

The memory management unit (MMU) performs every virtual-to-physical translation in hardware. The OS builds and maintains the page tables, but because the hardware has to interpret them, the hardware dictates:

- which **memory management modes** exist (page-based, segment-based, or both);
- which **page sizes** are possible;
- the **virtual and physical address formats**, since the MMU must understand both.

The hardware also supplies designated registers: in a paging system a register points to the active page table, and in a segmentation system registers hold the segment base address, the segment size and the number of segments.

What remains in software, and is therefore more flexible, is the **allocation** of memory to processes and the **replacement policy** that decides what to evict. The lecture concentrates on these software decisions.

#### Address formats on 64-bit platforms

The lecture compares two 64-bit address formats, one with two page table levels and one with three, both using 4KB (2^12-byte) page frames. Both therefore have a 12-bit offset, and the remaining 64 - 12 = 52 bits are divided among two or three index fields.

#### The Pentium x86 page table entry

Beyond the generic present, dirty and accessed bits, which keep their usual meaning, the x86 page table entry (PTE) has:

| Field | Meaning |
|---|---|
| R/W | A single permission bit: 0 means the page may only be read; 1 means it may be read and written. |
| U/S | Whether the page may be accessed from user mode, or only from supervisor (kernel) mode. |
| Caching-control bits | Control the hardware caching subsystem for the page, for example whether caching is disabled. |
| Unused bits | Not used by the hardware. |

The MMU checks these bits on every access. When the access is not allowed, it raises a page fault, and the error code it pushes on the kernel stack is generated from some of these PTE flags.

### What is segmentation, how does it differ from paging, and how are the two combined on x86?

#### Paging versus segmentation

Paging is one way to decouple virtual from physical memory; segmentation is the other.

| | Paging | Segmentation |
|---|---|---|
| Unit of allocation | Fixed-size pages mapped to equal-size frames | Flexibly sized segments, each a logically meaningful part of the address space (code, heap, data, stack) |
| Arbitration | Page tables | Segment registers supported by the hardware |
| Use today | The dominant mechanism in modern OSs | Mostly combined with paging, or kept for backward compatibility |

Segments, like pages, can be mapped to regions of physical memory and swapped in and out.

#### Translating a segmented address

A virtual address in segmented mode consists of a **segment selector** and an **offset**:

1. The selector indexes a **descriptor table**, which yields the segment's physical base address.
2. The base address plus the offset gives the **linear address** of the reference.

In its pure form a segment occupies a contiguous section of physical memory and is defined by its base address and its **limit registers**.

#### Segmentation and paging together

In practice the two are stacked: segmentation turns the logical address into a linear address, and the linear address is passed to the paging unit, which translates it to the physical address. Which combination is available is a hardware decision. Intel x86_32 supports both segmentation and paging. Intel x86_64 still supports segmentation for backward compatibility, but its default mode uses paging alone. Linux supports up to 8K segments per process and another 8K global segments.

### What are inverted page tables and hashing page tables, and why would a system use them?

#### The motivation

A standard page table is per process and sized to the **virtual** address space. High-end platforms have physical memory on the order of tens of terabytes, while a virtual address space can reach petabytes and beyond. A table sized to **physical** memory would be far smaller.

#### Inverted page tables

An inverted page table has one entry per physical page frame and a single instance for the whole system, not one per process. A logical address carries the **process id (PID)** of the process making the reference, the virtual page and the offset. Translation works as follows:

1. The OS scans the inverted page table linearly for the entry whose PID and virtual page match the reference.
2. The **index** of the matching entry is the frame number.
3. The frame number combined with the offset gives the physical address.

The table is not ordered: physical frames are handed to processes arbitrarily, so two consecutive entries may belong to two different processes. There is no clever search that beats the linear scan. The translation lookaside buffer (TLB) absorbs most lookups, but the scans still happen often enough to be a cost.

#### Hashing page tables

Inverted page tables are often supplemented by **hashing page tables**. The address is hashed, and the hash selects a short linked list of candidate entries. The search then checks only those few candidates instead of scanning the whole table.

### What are the benefits and costs of larger pages?

Beyond the 512-fold shrink from 4KB to 2MB pages, Linux on x86 offers a third size:

| Linux page type | Size | Offset bits |
|---|---|---|
| Default | 4KB | 12 |
| Large page | 2MB | 21 |
| Huge page | 1GB | 30 |

Other platforms offer other sizes: Solaris 10 on SPARC supports 8KB, 4MB and 2GB pages.

#### Worked example: table size reduction from 4KB to 1GB pages

For a fixed address size, the number of page table entries is 2^(address bits - offset bits), so each extra offset bit halves the table.

```
2MB -> 1GB:  30 - 21 = 9 more offset bits  ->  2^9  = 512 times fewer entries
4KB -> 1GB:  30 - 12 = 18 more offset bits ->  2^18 = 262,144 times fewer entries
```

**Answer:** huge pages shrink the table by another factor of 512 relative to large pages. Fewer, larger pages also mean more TLB hits, because each cached translation covers more memory.

#### The cost: internal fragmentation

A large page that is not densely used leaves unused space inside the page. That wasted memory is **internal fragmentation**, and it grows with the page size. This is why 4KB pages remain the common default, and large and huge pages are used mainly where memory is dense and large, such as databases and in-memory data stores.

### What is external fragmentation, and how can an allocator limit it?

#### Kernel-level and user-level allocators

A memory allocator decides which physical pages back a given virtual memory region.

- **Kernel-level allocators** allocate pages for the kernel and for the static state of a process when it is created (its code, its stack and so forth), and they track the free memory in the system.
- **User-level allocators** manage dynamic process state, the heap, through `malloc` and `free`. They obtain memory from the kernel's free pages; once the kernel has handed that memory over, it is no longer involved in managing it. User-level allocators differ in tradeoffs such as cache efficiency and behavior under multithreading. The lecture focuses on kernel-level allocators, whose design principles some user-level allocators share.

#### External fragmentation

**External fragmentation** occurs when interleaved allocations and frees leave noncontiguous holes of free memory, so a request for a large contiguous block fails even though enough total memory is free. To limit it, an allocator must lay out memory so that freed frames can be **coalesced** into larger contiguous areas.

#### Worked example: 16 page frames

The system manages 16 page frames. Requests are for 2 or 4 contiguous frames, and the pending requests are one 2-frame request followed by three 4-frame requests. After all four are placed, the 2-frame allocation is freed, and a new 4-frame request arrives.

An FCFS allocator places each request right after the previous one:

```
Frames:      0-1   2-5   6-9   10-13   14-15
Allocated:   A(2)  B(4)  C(4)  D(4)    free
Free A:      free  B     C     D       free
Free frames: 0, 1, 14, 15 -> 4 frames, in two separate holes
```

The new 4-frame request cannot be satisfied: four frames are free, but they are not contiguous.

An allocator that knows requests come in sizes of 2 and 4 places 4-frame requests on 4-frame boundaries and leaves a gap after the 2-frame allocation:

```
Frames:      0-1   2-3   4-7   8-11   12-15
Allocated:   A(2)  free  B(4)  C(4)   D(4)
Free A:      free  free  B     C      D
Free frames: 0-3 -> 4 contiguous frames
```

**Answer:** with the aligned layout the new 4-frame request succeeds in frames 0-3. Freeing A coalesces with the deliberate gap into one contiguous block, which FCFS placement could not produce.

### How do the Linux buddy and slab allocators work, and what problem does each one solve?

#### The buddy allocator

The buddy allocator starts from a free, contiguous region whose size is a power of two. On a request it repeatedly halves a free chunk, each half also a power of two, until it reaches the smallest power-of-two chunk that satisfies the request. On a free, a chunk checks its **buddy**, the other half of the chunk it was split from. If the buddy is also free, the two merge into the larger chunk, and the check repeats one level up, so coalescing can run all the way back to the original region. Without this structure the allocator would have to scan neighboring pages to find out which are free and how far a free area extends; with it, coalescing is fast.

Chunks are powers of two so that a chunk's address and its buddy's address differ in exactly one bit. For two 4-unit buddies, one starts at 0b000 and the other at 0b100 (address 4).

#### Worked example: buddy allocation from a 64-unit region

```
Start:        [64 free]
Request 8:    64 -> 32 + 32;  32 -> 16 + 16;  16 -> 8 + 8
              allocate the first 8 (A)
Request 8:    allocate the other 8 from the same 16 (B)
Request 4:    split the second 16 -> 8 + 8;  8 -> 4 + 4
              allocate a 4 (C)
Free A:       A's buddy B is still in use -> no merge; a free 8 sits alone
Free B:       B's buddy A is free -> merge into a free 16
              that 16's buddy holds C -> merging stops at 16
```

**Answer:** after the two frees the region holds a free 16, the 16 containing C and its free remainder (a free 4 and a free 8), and the untouched free 32. Freeing one 8 briefly leaves fragmentation; freeing its buddy repairs it. Starting instead from the empty 64-unit region, a single 1-unit request would split all the way down to 1, and freeing it would coalesce all the way back up to 64.

#### Internal fragmentation in the buddy allocator

Because every chunk is a power of two, a request that is not a power of two wastes the rest of its chunk. Many Linux kernel data structures are far from a power of two; the task struct that represents a process or thread is 1.7KB, so a buddy allocation for it rounds up and wastes the difference.

#### The slab allocator

The slab allocator builds **object caches** on top of **slabs**, which are contiguously allocated regions of physical memory. At startup the kernel pre-creates a cache for each common object type, such as the task struct or directory entry objects. An allocation takes a free element from the matching cache. If the cache has no free element, the kernel allocates another slab, a further piece of contiguous memory, for the slab allocator to manage.

| Problem | Why the slab allocator avoids it |
|---|---|
| Internal fragmentation | Each slot is exactly the size of the object stored in it. |
| External fragmentation | A cache stores only objects of one size, so a freed slot always fits the next object of that type; no unfillable gaps form. |

### Can you work through a case where least recently used (LRU) replacement fails? Which pages must the replacement algorithm never choose?

#### Worked example: an 11-page loop with 10 frames

An array of 11 page-sized entries is accessed in a loop, one page after another, on a system with 10 physical page frames. Replacement is LRU.

| Access | Frames hold (oldest first) | Fault? | Evicted |
|---|---|---|---|
| 1 to 10 | 1 ... 10 | yes, each one (cold) | none |
| 11 | 2 ... 11 | yes | 1 |
| 1 | 3 ... 11, 1 | yes | 2 |
| 2 | 4 ... 11, 1, 2 | yes | 3 |
| 3 | 5 ... 11, 1, 2, 3 | yes | 4 |
| ... | ... | yes | always the next page the loop needs |

**Answer:** every access faults, so 100% of accesses are demand paged. The least recently used page is always the one the loop needs next. LRU is only a heuristic, and this pathology is why OSs can be configured to use different replacement policies.

#### Pages excluded from replacement

Some pages must stay in memory, or keep the same physical address for their whole lifetime, for instance buffers used by devices that do direct memory access (DMA). The OS **pins** such pages, which disables swapping for them. Pages holding important kernel state and other pages used for I/O operations are likewise **non-swappable**. The replacement algorithm must not consider any of them.

Linux exposes tuning knobs for the rest: the threshold that triggers swapping, how many pages are replaced in a given period, and page categories that narrow the replacement decision. The swap partition does not have to be on disk; it can sit on a flash device, or even in the memory of another node.

### What happens to the other sharers after a copy-on-write copy? How do checkpointing, rewind-replay and migration use the same MMU support?

#### After a copy-on-write fault

On a copy-on-write (COW) fault the OS copies the page for the writing process. Whether the original page then loses its write protection depends on how many other processes still share it. If other references to the write-protected page remain, the page stays protected so that their writes also fault and get their own copies. If no other process still shares it, the protection can be removed.

#### Checkpointing

Checkpointing is a failure and recovery technique: the OS periodically saves a process's state, so that after a failure the process restarts from a known, recent state instead of being reinitialized.

| Approach | How it works | Cost |
|---|---|---|
| Pause and copy | Stop the process and copy its entire state. | Simple, but disrupts execution for the whole copy. |
| Write-protect and track dirty pages | Write-protect the process state and copy it all once while the process keeps running; use the MMU's dirty tracking to find pages modified since, and copy only the diffs of those pages. | Less disruption; produces **incremental checkpoints**. |

Incremental checkpoints make recovery harder, because the process state has to be rebuilt from several diffs. The diffs can instead be aggregated in the background into more complete checkpoints.

#### Rewind-replay

Debugging can use the same mechanism. **Rewind** restarts the process from an earlier checkpoint; **replay** re-executes from there to try to reproduce the error. If the error does not reappear, the debugger moves back to older and older checkpoints until it does.

#### Migration

**Migration** checkpoints a process to another machine and restarts it there. It is useful for disaster recovery and for consolidation, packing work onto as few machines as possible. One implementation repeats checkpoints in a fast loop: each round copies only the pages dirtied since the previous round, until so few dirty pages remain that a final pause-and-copy is acceptable, or unavoidable.

#### Worked example: checkpoint frequency quiz

The more frequently you checkpoint, (a) the more state you checkpoint, (b) the higher the overheads of checkpointing, (c) the faster you can recover from a fault, or (d) all of the above.

**Answer:** (d), all of the above. Frequent checkpoints put the latest checkpoint closer to the point of failure, so less execution has to be replayed and recovery is faster. They also cost more: with checkpoints spaced out, many writes to the same page collapse into one dirty page per checkpoint, while frequent checkpoints capture more of those individual writes, so more state is copied and overhead rises. Faster recovery is bought with higher overhead.

## P3L3

### What is inter-process communication, and what happens when two processes on the same machine talk over a socket?

#### Definition

Inter-process communication (IPC) is the set of mechanisms the OS must support to let multiple processes interact with each other. That covers three kinds of interaction: synchronization, coordination and communication. The categories overlap. When processes exchange messages they also synchronize, since a receiver learns that the sender has reached the point of sending. When processes synchronize, for instance through a mutex-like structure, they also communicate where each one is in its execution. This is why synchronization primitives count as IPC mechanisms, even though this lecture concentrates on message-based and memory-based IPC.

#### Sockets on one host

A socket created with `socket` gets a kernel-level buffer plus whatever kernel processing is tied to it. For a Transmission Control Protocol/Internet Protocol (TCP/IP) socket, that is the entire TCP/IP protocol stack. Between machines, the buffer sits between the process and the network device that sends the data.

When both processes are on the same machine, the OS skips most of the protocol stack instead of sending the data onto the network only to receive it back. This stays hidden from the programmer, though it can be detected through performance measurements.

### How do processes agree on a System V shared memory key, and what do detach and close actually do?

#### Getting the key to the other processes

In System V (SysV) shared memory, the key passed to `shmget` is not created by the OS; the application supplies it. When a process creates a segment, the OS allocates the physical memory and associates the segment with that key, which then identifies the segment system-wide. Every other process that wants the segment must obtain the same key. There are two routes:

- **Distribute it.** The creator tells its peers the key through some other channel: another form of IPC, a file, or a command line argument.
- **Derive it.** Each process computes the key independently with `ftok(pathname, proj_id)`. `ftok` is essentially a hash function and is deterministic: the same `pathname` and `proj_id` always give the same key. Processes that agree in advance on the two arguments therefore arrive at the same key without exchanging anything.

#### What detach does

Attaching (`shmat`) makes the OS establish valid mappings from a range of the process's virtual addresses to the physical pages backing the segment. Detaching (`shmdt`) is the reverse, at the level of page tables: the OS invalidates the virtual-to-physical mappings for the virtual address region that corresponded to the segment in that process, so those PTEs are no longer valid. Only that process's mappings change. The physical pages, the other processes' mappings and the segment itself are untouched, which is why a detached segment can be attached again later. A segment that outlives its processes can be listed with `ipcs -m` (plain `ipcs` lists every IPC facility) and removed with `ipcrm -m <shmid>`.

#### Portable Operating System Interface (POSIX): close versus unlink

POSIX shared memory names the region with a file descriptor, so the same split between "stop using it" and "destroy it" appears in a different form:

| Call | Effect |
|---|---|
| `munmap` | Detaches: removes the region's mapping from this address space |
| `close` on the descriptor | Removes the file descriptor from this process only; the region still exists |
| `shm_unlink` | Deletes the shared memory data structures and frees the region |

The lecture calls the second operation "shared memory close", but POSIX has no `shm_close`; it is the regular `close` on the descriptor. Closing is therefore not enough to release the memory. A process that closes the descriptor and never calls `shm_unlink` leaves the region allocated, much as a SysV segment survives `shmdt` until `shmctl` with `IPC_RMID`.

### Can you work through the steps to set up a mutex shared by two processes in a SysV segment?

Beyond the struct layout (the segment cast to a struct holding the data buffer and the mutex), the order of the calls matters, because the mutex must be initialized in place inside the segment with the process-shared attribute already set.

#### Worked example: process-shared mutex in a SysV segment

The lecture's POSIX threads (pthreads) example uses these values: `ftok` is given `argv[0]`, the pathname of the program executable, and the integer 120; the segment is 1KB.

| Step | Call | Purpose |
|---|---|---|
| 1 | `ftok(argv[0], 120)` | Derive the segment key. Any process using the same executable path and 120 gets the same key. |
| 2 | `shmget(key, size, flag)` with a size of 1KB | Create or open a 1KB segment, passing some flags such as permissions. |
| 3 | `shmat(...)` | Attach the segment. The returned `shm_address` is a virtual address in this process that points at the shared physical memory. |
| 4 | Cast `shm_address` to `shm_data_struct_t *` | View the region as the struct with two fields: the data and the mutex that guards it. |
| 5 | Create a mutexattr struct | Hold the mutex's attributes. |
| 6 | Set the pshared attribute to `PTHREAD_PROCESS_SHARED` | Make the mutex visible across processes rather than private to one. |
| 7 | Initialize the mutex with that attribute struct, passing a pointer to the mutex field inside the shared struct | The mutex now lives in the shared region, not in this process's private memory. |

**Answer:** the result is a mutex that both processes can lock and unlock. A condition variable intended for shared use is set up the same way. After initialization, these primitives are used exactly like ordinary mutexes and condition variables in a multithreaded pthreads program; nothing in their usage differs.

### How would you design a shared-memory channel between two multithreaded processes: how many segments, how large, and what if a message does not fit?

The OS does not restrict how shared memory is used. Once it provides the region it is out of the way, so the programmer decides the layout, the data passing protocol and the synchronization. Take two multithreaded processes whose threads communicate through shared memory.

#### How many segments

| Option | What you must build | Cost |
|---|---|---|
| One large segment | A manager responsible for allocating and freeing memory within the region | You write and maintain that manager yourself |
| Multiple segments, one per pairwise communication | A pool of segments created ahead of time, and a way to hand them out, such as a queue of segment ids | Creating segments up front avoids paying segment-creation cost in the middle of execution |

With the pool design, a thread does not know in advance which segment it will get for a given communication. If the peer needs to know, the sender passes the chosen segment id to it through another mechanism, for example a message queue.

#### How large each segment is

If the data size is known up front and is static, make every segment that size; this works well. It has two problems:

1. Data sizes may be dynamic rather than static, and a single fixed size does not fit them.
2. It caps the largest transfer at the segment size, and the OS typically limits the maximum segment size, so the cap cannot be raised arbitrarily.

#### Messages larger than a segment

To support messages potentially much larger than a segment, transfer the data in rounds:

1. The sender writes one chunk of the message into the segment.
2. The receiver reads the chunk and saves it elsewhere.
3. Repeat until the whole message has been received.

This needs a protocol that tracks the progress of the transfer through the region. The region is typically cast to a struct with three parts:

```
struct {
    data buffer         /* the current chunk */
    sync construct      /* for example a process-shared mutex */
    progress flags      /* track how far the transfer has got */
}
```

## P3L4

### What is a counting semaphore? How do you use the POSIX semaphore API to make a semaphore behave like a mutex?

#### Counting semaphores

A semaphore lets us express count-related synchronization requirements. Beyond the binary case, it is initialized with some positive integer value N, and that value sets how many threads may be inside at once:

- A thread arriving at a semaphore with a nonzero value decrements the value and proceeds.
- A thread arriving at a semaphore with a value of zero waits.
- A thread leaving the critical section posts to (signals) the semaphore, which increments the value.

The number of threads allowed to proceed at a given time therefore equals the initialization value. To let exactly five producers produce an item at the same time, initialize the semaphore with 5: it counts down and admits exactly five threads before the rest must wait.

| Event | Value before | Value after | Result |
|---|---|---|---|
| Producers 1 to 5 arrive, one after another | 5, 4, 3, 2, 1 | 4, 3, 2, 1, 0 | All five proceed |
| Producer 6 arrives | 0 | 0 | Waits |
| Producer 1 leaves and posts | 0 | 1 | One slot free |
| Producer 6 decrements | 1 | 0 | Proceeds |

The wait and post operations are historically written P and V, after Dijkstra's Dutch *proberen* (to test) and *verhogen* (to increase).

#### The POSIX semaphore API

The POSIX application programming interface (API) defines one type, `sem_t`, and three operations on it:

| Operation | What it does |
|---|---|
| `sem_init(&sem, pshared, count)` | Creates the semaphore with initial value `count`; `pshared` says whether it is shared across processes |
| `sem_wait(&sem)` | Waits on the semaphore: decrements the value, blocking while it is zero |
| `sem_post(&sem)` | Posts: increments the value, releasing a waiter |

#### Worked example: mutex via semaphore quiz

Setup: complete `sem_init(&sem, ?, ?)` so that the semaphore behaves identically to a mutex used by threads within a single process.

```c
sem_t sem;
sem_init(&sem, 0, 1);   // pshared = 0, count = 1
sem_wait(&sem);         // 1 -> 0: this thread enters; later arrivals wait
/* critical section */
sem_post(&sem);         // 0 -> 1: identical to unlocking the mutex
```

**Answer:** `sem_init(&sem, 0, 1)`. The pshared argument is 0 because the threads belong to one process and the semaphore is not shared across processes. The count is 1 so that `sem_wait` admits exactly one thread at a time, and `sem_post` frees the semaphore the same way an unlock frees a mutex.

### Are the software-only spinlocks in the lecture quizzes correct and efficient?

#### Worked example: spinlock quizzes 1 and 2

Quiz 1:

```c
spinlock_lock(lock):
    spin:
    if (lock == free) { lock = busy; }
    else { goto spin; }
```

Quiz 2:

```c
spinlock_lock(lock):
    while (lock == busy); // spin
    lock = busy;
```

**Answer:** both are neither correct nor efficient. They are inefficient because the loop keeps executing on the CPU for as long as the lock is busy. They are incorrect because several threads can see the lock free at the same time and all go on to set it busy; the check and the set are separate steps, so more than one thread enters the critical section. No purely software version fixes this; the check and the set must be one atomic instruction, as the review questions' atomics answer explains.

### What Linux API does the lecture give for reader/writer locks, and what are the two meanings of "monitor"?

Linux provides a reader/writer lock type, `rwlock_t`, with separate operations to lock and unlock it for reading and for writing; the notes name the read pair `read_lock` and `read_unlock`. "Monitor" names both the high-level construct and a programming style: bracketing a critical section with explicit enter and exit code built from mutexes and condition variables.

### How are shared memory multiprocessors organized, and what can happen when a CPU writes to its cache?

#### Bus-based and interconnect-based multiprocessors

A multiprocessor has more than one CPU and a memory unit that all of them can access. Shared memory multiprocessors are also called symmetric multiprocessors (SMPs). Two configurations connect the CPUs to memory:

| Configuration | Memory references in flight | Notes |
|---|---|---|
| Bus-based | One at a time, whether the references address one memory module or several | More common in the past |
| Interconnect-based | Several at once, one to each connected memory module | More common in current systems |

Each CPU in an SMP has its own cache. Caches hide memory latency, and on an SMP the latency they hide is larger, because CPUs contend for the shared memory components.

#### Write policies

When a CPU writes, three things can happen:

| Policy | Where the write goes |
|---|---|
| No write to the cache (unnamed in the lecture) | Straight to main memory; any cached copy of that location is invalidated |
| Write-through | To the cache and to memory at the same time |
| Write-back | To the cache immediately; to main memory later, for example when the cache entry is evicted |

### What is cache coherence? How do write-invalidate and write-update differ, what does each trade off, and what does this mean for the cost of atomic instructions?

#### Non-cache-coherent and cache-coherent architectures

When several CPUs cache the same data `X` and one of them writes a new value, the question is who keeps the other copies consistent.

- On a **non-cache-coherent (NCC)** architecture, the hardware does not update the other caches. Software has to deal with the problem; otherwise the caches are incoherent.
- On a **cache-coherent (CC)** architecture, the hardware takes all the steps needed to keep the caches coherent.

#### Write-invalidate and write-update

CC hardware uses one of two strategies:

- **Write-invalidate (WI)**: when one CPU updates its copy of `X`, the hardware invalidates every other cached copy of `X`. A later reference to `X` on those CPUs misses and goes to memory before `X` is cached again. Memory itself is kept current with write-through or write-back.
- **Write-update (WU)**: when one CPU updates its copy of `X`, the hardware updates every other cached copy. A later access to `X` on any CPU hits in the cache and returns the new value.

#### The tradeoff

| | WI | WU |
|---|---|---|
| What crosses the interconnect | Only the address of `X`, not its value: lower bandwidth | The new value, to every cache holding `X` |
| Another CPU reads `X` right after the write | Misses and pays a main-memory access | Hits immediately; programs that need the new value on another CPU right away benefit |

WI has a second advantage. Once the other copies are invalidated, further changes to `X` need no further invalidations: a cache either has an entry for `X` or it does not. If no other CPU needs `X` soon, `X` can change many times on one CPU, and the coherence cost is amortized over all of those changes.

#### Why atomics cost more than ordinary instructions

Beyond bypassing the cache and always triggering coherence traffic, an atomic on an SMP costs more than on a single-CPU system, because it also contends on the shared bus or interconnect.

### Which spinlock performance goals conflict with each other, and why is there no single best spinlock design?

#### Worked example: conflicting metrics quiz

Setup: among the three goals (1) reduce latency, (2) reduce delay (waiting time), and (3) reduce contention, which pairs conflict? Options: 1 with 2, 1 with 3, 2 with 3.

| Pair | Conflict? | Why |
|---|---|---|
| 1 and 3 | Yes | Low latency means executing the atomic as soon as possible, so the lock operation incurs an atomic immediately, which adds contention on the network |
| 2 and 3 | Yes | Low delay means spinning on the lock continuously while it is held, to notice the release as soon as possible and try to acquire it; this also creates contention |
| 1 and 2 | Not marked | Whether they conflict depends on the algorithm, so there is no general answer |

**Answer:** 1 conflicts with 3, and 2 conflicts with 3. Both latency and delay improve by touching the lock sooner and more often, and every such touch is traffic on the shared bus or interconnect.

#### No single best lock

Because the goals pull against each other, each lock design picks a point in the tradeoff. The lecture's Sequent Symmetry measurements show the ranking flipping between light and high load. The design should follow the expected workload: light or high load, architectural features, the number of processors, and whether the hardware uses WI or WU.

### Can you work through the memory contention a test-and-test-and-set spinlock generates on release, under write-update and under write-invalidate?

#### Worked example: test and test and set spinlock quiz

Setup: an SMP with N processors spins on a test-and-test-and-set lock. When the lock is freed, what is the complexity of the memory contention, relative to N, on a CC system with WU and on one with WI?

**WU: O(N).** The release updates every spinner's cached copy, so all processors see at once that the lock is free and each issues one `test_and_set`. There are as many memory references as `test_and_set` operations, about N. The failed `test_and_set` operations also trigger coherence traffic, but under WU it only updates the other caches with the value busy. A spinner whose copy was busy before and is busy after keeps spinning on its cached copy without going to memory.

**WI: O(N^2).** Every `test_and_set` issued after the release, successful or not, invalidates every spinner's cached copy, including the copies of processors that had already re-read the lock as busy. Up to N processors see the lock free and issue a `test_and_set`; each of those invalidates up to N cached copies, and each invalidated processor goes back to memory to re-read, so the references are on the order of N x N = N^2.

**Answer:** O(N) with WU, O(N^2) with WI. The difference is what the coherence traffic from a failed atomic does to the other spinners: WU leaves them a valid busy copy to keep spinning on, while WI throws their copy away and sends them back to memory.

### How is a static delay computed? Can you work through the two-contender example?

A static delay combines fixed information, such as the identifier (ID) of the CPU the process runs on, with the length of the critical section: one process delays one critical-section length, another delays two, and so on.

```
delay = CPU ID x critical-section length
```

#### Worked example: two contenders on CPU 1 and CPU 32

Only two processes contend for the lock, one on CPU 1 and one on CPU 32. With the formula above:

```
CPU 1:  1 x critical-section length  =  1 critical-section length
CPU 32: 32 x critical-section length = 32 critical-section lengths
```

**Answer:** the process on CPU 32 waits about 32 critical-section lengths even though there is no contention to spread out. Its delay comes from its CPU ID, not from the load.

### How large is the flags array of Anderson's queueing lock on a 32-CPU system?

#### Worked example: queueing lock array quiz

Setup: each array element holds one of two values, `has_lock` (say 0) or `must_wait` (say 1). The system has 32 CPUs. Is the array 32 bits, 32 bytes, or neither?

Two values fit in one bit, which suggests 32 bits, and one byte per element suggests 32 bytes. Both ignore the condition that makes the lock's contention win work: each element must sit on its own cache line. If two flags shared a line, writing one would invalidate the line for the processor spinning on the other. The size therefore depends on the cache line size:

```
32 elements x 64B per cache line = 2048B = 2KB
```

**Answer:** neither. With a 64-byte cache line the array is 2KB; on an architecture with a different cache line size it is 32 times that cache line size.

## P3L5

### How does the operating system support so many different devices without being specialized for each one? What are the main classes of devices, and what interface does each expose?

#### The device driver framework

The manufacturer of a device is responsible for supplying drivers for every OS the device will be used with; a new HP printer typically means downloading HP's driver. The OS, in turn, standardizes its interface to drivers by providing a **device driver framework** that manufacturers write their drivers within.

This decouples the OS from any fixed set of devices. Switching a hardware component means switching its driver, while the rest of the OS and the applications are unaffected. The OS gets two properties from this:

- **Device independence**: the OS does not have to be specialized for each specific device.
- **Device diversity**: the OS can support arbitrarily different types of devices; each one just needs another driver.

#### Device classes

| Class | Example | Granularity | Standard interface | Key property |
|---|---|---|---|---|
| **Block** | disks | fixed-size blocks delivered over the CPU interconnect | read a block, write a block | individual blocks can be accessed directly: with ten blocks on a disk you can request the ninth |
| **Character** | keyboards | a serial sequence of characters | get a character, put a character | sequential stream, one character at a time |
| **Network** | network interface cards (NICs) | in between: more than a character, but no fixed block size | neither block nor character | a stream of data chunks of potentially different sizes |

The interface a device exposes to the OS is standardized by its class, so every block device must support reading and writing a block and every character device must support getting and putting a character. How each operation is carried out remains device specific, and that is the driver's job.

### How does the OS represent devices as files, which devices are input or output, and what are the pseudo devices?

On UNIX-like systems every device appears as a special file under `/dev`, handled by special filesystems such as tmpfs and devfs, so processes reach devices with the ordinary file interface. Linux also supports **pseudo** (or virtual) devices, which appear under `/dev` but do not represent actual hardware.

| Lecture quiz | Answer |
|---|---|
| Input, output, or both? | Keyboards and microphones are input; speakers and displays are output; hard disk drives, NICs and flash cards are both |
| Three commands that write to `/dev/lp0` | All three do the same thing: print to the lp0 printer device |
| Pseudo devices | `/dev/null` accepts and discards all output; `/dev/random` (with `/dev/urandom`) produces pseudo-random bytes |
| Looking at `/dev` | Entries include `hda`/`sda` (drives: hard drives, solid state disks (SSDs), CD-ROMs), `tty` (terminals), `null` (the null device) and `lp` (printers) |

### Can you work through the DMA vs. programmed I/O (PIO) quiz? For which transfer sizes does each one win?

#### Worked example: DMA vs. PIO

Setup from the lecture: a store to a device register costs 1 cycle, configuring the DMA controller costs 5 cycles, and the bus is 8 bytes wide. With PIO, every 8 bytes of data cost one store. Both methods begin with the same write to the command register, so that write cancels out of the comparison.

```
PIO data cost = ceil(S / 8) stores * 1 cycle  = ceil(S / 8) cycles
DMA data cost = 1 configuration     * 5 cycles = 5 cycles

PIO is cheaper when ceil(S / 8) < 5, i.e. at most 4 stores, i.e. S <= 32 bytes
equal cost at exactly 5 stores:  33 <= S <= 40 bytes
DMA is cheaper when ceil(S / 8) > 5, i.e. S > 40 bytes
```

| Device | Typical transfer | PIO cost | DMA cost | Better |
|---|---|---|---|---|
| Keyboard | one keystroke, a byte or two | 1 cycle | 5 cycles | PIO |
| NIC, small packet | 32 bytes | 4 cycles | 5 cycles | PIO |
| NIC, 1500-byte packet | 1500 bytes | 188 cycles | 5 cycles | DMA |

**Answer:** keyboard: PIO. NIC: it depends on the transfer size. PIO wins while a transfer needs fewer than five stores (up to 32 bytes on an 8-byte bus); past 40 bytes DMA wins, because its cost stays at the one 5-cycle configuration step no matter how large the transfer is, while PIO's cost grows with every 8 bytes.

### What does a device need to provide for OS bypass to be possible, and how can several processes share one device?

Beyond mapping registers into the process and keeping coarse-grained control, OS bypass places a requirement on the device's register set. The device must have enough registers that the OS can map some of them into one or more user processes while keeping a few for itself, so it can still interact with the device at a high level (enable or disable it, grant more processes access). If the device has too few registers and reuses the same ones for both data movement and control, OS bypass is not possible.

With enough registers, the OS can assign different subsets to different user processes, so one device is shared across several processes, each talking to it directly through its own subset. To demultiplex, a NIC receiving a packet peeks at the destination port number and must know which socket ports each process is using.

### What is the difference between synchronous and asynchronous I/O? How does it relate to polling and interrupts, and to the way Flash handles I/O?

When a process makes an I/O request it usually needs some response from the device, even if only an acknowledgement. What happens to the calling thread in the meantime depends on the kind of request.

| | Synchronous I/O | Asynchronous I/O |
|---|---|---|
| Calling thread after issuing the request | blocks | continues immediately |
| Where it waits | the kernel places it on the wait queue associated with the device | it does not wait |
| How it gets the result | becomes runnable again when the response is available | either the process checks later whether the response is available, or the kernel notifies it that the operation is complete and the results are available |

The two ways of learning that an asynchronous operation finished mirror the two device-to-CPU paths. Checking periodically is the polling interface: the process chooses when to look, but has to keep checking until the results are there. Notification is the interrupt interface: the process does not have to check, because it is told when the results are ready.

Flash, from P2L5, only mimicked asynchronous I/O. It handed potentially blocking I/O (basically disk reads) to separate helpers, which in Flash's design are processes; each helper performs an ordinary synchronous operation and blocks, while the main event-driven process carries on. That is user-level emulation built from synchronous calls. True asynchronous I/O is supported by the OS itself: the calling thread issues the request and continues, with no helper blocking on its behalf.

### Can you walk a file read or write through the block device stack, step by step?

1. The process calls `read` or `write` on a file through the POSIX API.
2. The filesystem maps the file region to an exact device and block.
3. It issues a generic read block or write block operation to the generic block layer, which passes it to the right driver and interprets the driver's errors, notifications and responses.
4. The driver handles the device's specific protocol.

### How does an inode identify a file and index its blocks? How does a file grow, and why does this structure support both sequential and random access?

A file is uniquely identified by its inode. Inodes are uniquely numbered (in ext2, from 1 to some maximum), so a file is identified by the number of its inode. Besides the list of the file's blocks, the inode holds metadata: ownership and the accounting information that system calls like `stat` return.

**Growing a file.** If a file has 5 blocks and needs more storage, the filesystem allocates a free block and updates the inode with a sixth entry pointing to it. Nothing else has to move, and the new block can sit anywhere on the device.

**Access patterns.** Because the inode is an ordered list of block references:

- **Sequential access**: take the next index in the list.
- **Random access**: compute from the block size which block reference is needed, then follow it.

#### Worked example: finding the block for a byte offset

With 1KB (1024-byte) blocks, a read at byte offset 5000:

```
block index  = floor(5000 / 1024) = 4      (index 4 counting from 0, the fifth entry)
within block = 5000 - 4 * 1024    = 904
```

**Answer:** follow the inode's fifth block pointer and read from byte 904 of that block (index 4 is below the 12 direct pointers of the lecture quiz's inode, so it is a direct pointer; past 12 blocks the lookup goes through the indirect pointers). The file's first four data blocks never have to be read to get there, which is what makes random access cheap.

## P3L6

### Which technologies count as virtualization under Popek and Goldberg's definition? Can you work through the virtualization technology quiz?

A virtual machine (VM) is an efficient, isolated duplicate of the real machine. The key word for the quiz is *duplicate*: the hardware the VM sees must be identical, or at least very similar, to the physical platform underneath it.

#### Worked example: which of these are virtualization technologies?

The quiz lists VirtualBox, the Java Virtual Machine (JVM) and Virtual GameBoy, and asks which are virtualization technologies in the classical sense (check all that apply).

| Candidate | What it presents to the software on top | Duplicate of the real machine? |
|---|---|---|
| VirtualBox | The same kind of hardware as the physical platform (system virtualization) | Yes |
| JVM | A language runtime that gives Java applications system services and portability | No: its interface differs substantially from the underlying physical machine |
| Virtual GameBoy | An emulated GameBoy hardware platform | No: the emulated platform differs from the hardware the emulator runs on |

**Answer:** only VirtualBox. The JVM fails because it is a language runtime rather than a copy of the machine, and Virtual GameBoy fails because an emulator imitates foreign hardware rather than duplicating the host's.

### How does trap-and-emulate work, and what goes wrong when sensitive instructions do not trap?

#### What happens on a trap

Under trap-and-emulate the guest runs natively, and a privileged instruction from the guest causes the processor to trap to the hypervisor. The hypervisor then decides whether the operation is allowed:

- **Illegal operation:** the hypervisor can take punitive action, such as shutting down the VM.
- **Legal operation:** the hypervisor emulates it, so the guest OS receives the response it expected from the hardware.

Either way, the hypervisor's intervention must be invisible to the guest OS. The guest should not be able to tell that the hypervisor, or virtual machine monitor (VMM), stepped in.

(Paper, Popek & Goldberg: the paper's VMM is a control program with three parts. A *dispatcher* sits at the hardware trap entry point and receives every trap. An *allocator* decides which resources each VM gets, and is invoked whenever a trapped instruction would change a VM's resources. A set of *interpreter* routines, one per privileged instruction, simulates the effect of the trapped instruction. The construction works only if every instruction that could affect resource control actually traps.)

#### Worked example: the problematic instructions quiz

Setup: on pre-2005 x86, the privileged flags register was accessed with POPF and PUSHF, which failed silently when issued outside ring 0, where the hypervisor runs. What can occur as a result?

1. The guest could not request that interrupts be enabled.
2. The guest could not request that interrupts be disabled.
3. The guest could not find out the state of the interrupts-enabled bit.
4. All of the above.

Each of the first three needs access to the privileged register through these instructions. Because the failure is silent, the guest assumes the request completed, and may end up interpreting some other information on the stack as if the register had supplied it.

**Answer:** all of the above. Reading the interrupt state fails as well as setting it, and in every case the guest carries on as if the request had succeeded.

#### Why binary translation has to run dynamically

Binary translation inspects and rewrites guest code at runtime rather than once, ahead of execution. The reason is that the exact execution sequence depends on parameters that only exist at runtime: execution is input dependent. Translating statically up front cannot be done efficiently, and in some cases cannot be done at all without the input parameters.

### How is memory virtualized under full virtualization? What are shadow page tables, and how does the hypervisor keep them consistent?

#### The requirement

Under full virtualization the guest OS is unmodified, so it must keep observing what it would see if it owned the hardware: a contiguous, linear physical address space that starts at physical address 0.

#### Three kinds of address

| Address | Used by | Mapped by |
|---|---|---|
| Virtual address (VA) | Applications in the guest | The guest OS maps VA to PA |
| Physical address (PA) | The guest kernel, which thinks it owns this memory | The hypervisor maps PA to MA |
| Machine address (MA) | The real physical memory of the platform | n/a |

The same three-way distinction applies to page numbers and page frame numbers. Physical addresses that are contiguous from the guest's point of view can map to discontiguous machine addresses.

#### The naive scheme: two page tables

In effect there are two page tables, one kept by the guest (VA to PA) and one kept by the hypervisor (PA to MA). The MMU and TLB normally spare the OS from translating in software, but here only the second translation can use them:

```
guest app VA --[guest page table, in software]--> PA --[hypervisor table, MMU/TLB can help]--> MA
```

The first translation exists solely in software. That adds overhead on every memory reference, which is too expensive.

#### Shadow page tables

The alternative is a **shadow page table** kept by the hypervisor. The hypervisor looks at the VA to PA mappings the guest has set up and records, in the shadow table, the direct VA to MA mapping for each one. The hardware MMU uses the shadow table, so guest virtual addresses translate straight to machine addresses at native speed, and the guest OS never knows.

#### Keeping the shadow table consistent

The guest's table and the shadow table must agree. The hypervisor does two things:

- **Invalidate the shadow page table on a context switch.**
- **Write-protect the guest's page tables.** When the guest tries to set up a new mapping, the write traps into the hypervisor, and during the trap the hypervisor updates the shadow table to match.

#### Worked example: the BT and PV quiz

Setup: which of these causes a trap, exits the VM and passes control to the hypervisor under both binary translation (BT) and paravirtualization (PV)?

1. Access to a page that has been swapped out.
2. Update to a PTE.

| Event | Under BT (full virtualization) | Under PV | Always traps? |
|---|---|---|---|
| Access to a swapped-out page | The page is not present, so the hardware MMU faults to the hypervisor | Same hardware fault | Yes |
| PTE update | Traps only because the hypervisor write-protects the guest's page tables (the shadow scheme does this to track new mappings) | Traps only because the hypervisor withholds write access to the registered page table | Depends on whether the OS has write permission to the page tables it uses |

**Answer:** only the swapped-out page access. A missing page faults in the MMU regardless of the virtualization approach, while a PTE update traps only if the hypervisor has taken away the OS's write permission to its page tables, which is a design choice, not a guarantee.

In the designs the lecture describes, shadow tables under BT and registered tables under PV, a PTE update does trap (for PV, as the review questions' paravirtualization answer says). The quiz excludes it because that trap exists only while the hypervisor withholds write access to the page tables, a protection it chooses to set, so it is not guaranteed for every BT or PV system.

### How can a hypervisor overcommit memory and share identical pages across VMs?

(Paper, Rosenblum & Garfinkel: because the VMM controls the shadow page tables, it can page a VM out to disk and so **overcommit** machine memory, letting the memory allocated to all VMs exceed physical memory. The VMM, however, lacks the guest's knowledge of which pages are good eviction candidates. VMware's ESX Server addresses this with a **balloon** process, now usually called a balloon driver, that runs inside the guest. When the VMM wants memory back it inflates the balloon, and the guest uses its own page-replacement knowledge to choose the pages to give up.)

(Paper, Rosenblum & Garfinkel: many similar VMs waste memory on identical pages. ESX Server reclaims it with **content-based page sharing**: the VMM detects identical physical pages, points the shadow page tables at a single copy, and copies on write if the contents later diverge. For example, 30 Windows VMs need only one copy of the kernel in memory.)

### With hardware virtualization support, what can a guest do without exiting to the hypervisor? Is the split device driver model still relevant?

#### What the control structure buys

Beyond describing the state of each virtual CPU (vCPU), the hardware-walked control structure, the VM control structure (VMCS) on Intel and the VM control block (VMCB) on AMD, lets the hypervisor specify whether an operation such as a system call should trap. An operation marked not to trap stays in non-root mode and is handled by the guest OS, the privileged layer there, with no exit to root mode and no hypervisor involvement.

#### Worked example: the hardware virtualization quiz

Setup: with hardware support, guest VMs can run unmodified and can access the underlying devices. Is the split device driver model still relevant?

**Answer:** yes. In the split model every device request is consolidated in the service VM. That central point can make better decisions and enforce stronger policies about how a device is shared, and it does so without relying on the physical device to support the desired sharing behavior itself.

## P4L1

### What is a stub? Can you walk through the steps of a Remote Procedure Call (RPC), from server registration to the result reaching the client?

#### Stubs

In a local program, calling `add(i, j)` jumps to the address where `add` is implemented. With remote procedure call (RPC) the client can still call `add(i, j)` even though it holds no implementation of `add`. Execution still jumps somewhere else in the client's address space, but the target is a **client stub**: generated code that looks like the real `add` to the rest of the process. The stub creates a buffer, fills it with the procedure descriptor (`add`) and the arguments `i` and `j`, and hands it to the RPC runtime, which sends it over TCP/IP sockets or another transport.

On the server, the received packets go to the **server stub**. It parses the bytes, determines that this is a request for `add` with arguments `i` and `j`, and calls the server's local `add` with them. The result goes into a buffer that is sent back over the same connection; the client stub receives it, stores the result in the client's address space, and the client's call returns as if it had been local. Neither stub is written by the programmer.

#### The steps, in order

Before any client can bind, the server **registers**: it tells the world which procedures it supports, what arguments they take, and where it can be reached (IP address and port). Then each call goes through these steps:

| Step | Who | What happens |
|---|---|---|
| 1. Bind | Client | Finds and discovers a server that supports the needed functionality. For a connection-based protocol such as TCP, the connection is set up here. |
| 2. Call | Client | Makes the RPC call. Control passes to the client stub; the rest of the client blocks. |
| 3. Marshal | Client stub | Copies the arguments, which may sit in non-contiguous memory, into one contiguous buffer, because the transport needs a contiguous buffer. |
| 4. Send | Client RPC runtime | Sends the message with the protocol agreed during binding: TCP, User Datagram Protocol (UDP), or shared memory if both ends are on one machine. |
| 5. Receive | Server RPC runtime | Receives the message, checks which server stub it must be delivered to, and can apply access control here. |
| 6. Unmarshal | Server stub | Extracts the byte sequences from the buffer and populates the argument data structures. |
| 7. Actual call | Server | Once the arguments are allocated and set, calls the procedure implementation that is part of the server process. |
| 8. Result | Server, stubs, runtimes | The server computes the result or decides to return an error; it passes through the server stub back to the client, where the client stub delivers it and the call returns. |

### What must an Interface Definition Language (IDL) specify, and why does it carry a version number? How is this laid out in a SunRPC `.x` file?

#### Minimum contents

An Interface Definition Language (IDL) describes the interface a server exports. At a minimum that is the procedure name, the type of each argument, and the result type. It should also carry a **version number**, for two reasons:

- If several servers provide the same procedure, the version tells the client which one is the most up to date.
- It lets a client find the server whose version of the procedure fits the rest of the client program. Clients and servers therefore need not all be upgraded at the same time: upgrades can be incremental.

The IDL defines only the interface. The RPC system uses it to generate the stubs, the marshaling procedures, and information for service discovery; it is never used to implement the service.

#### The `.x` program definition

In SunRPC the interface is written in eXternal Data Representation (XDR). For a service that squares an integer, the `.x` file defines the argument and result types (`square_in` and `square_out`, each a struct holding one 32-bit `int`) and then the service:

| Element | Example | Role |
|---|---|---|
| Service name | `SQUARE_PROG` | Used by clients looking for a service to bind with. |
| Procedure | `SQUARE_PROC`, takes `square_in`, returns `square_out` | One service can hold one or more procedures. |
| Procedure id | 1 | Used internally by the runtime to identify the procedure. The programmer never uses it. |
| Version | `SQUARE_VERS` = 1 | Applies to the whole collection of procedures, not to one. |
| Service id | `0x31230000` | Lets the runtime tell services apart. User-defined services pick a value in `0x20000000` to `0x3fffffff`; the rest are predefined (for example for the network file system) or reserved. |

Two consequences follow. First, names never travel on the wire: the client program uses the service name, procedure name and version, while the runtime and the packets use the service id, procedure id and version id. Second, a server that does not support the requested version can reject the call, and one server can support several versions at once, so a procedure can be refined, or new procedures added, without upgrading every client and server together. On the client side, `SQUARE_VERS` is a compiled-in constant: a client that wants another version is recompiled, though no other client code changes.

### What is binding, and how does a registry decide which server a client gets?

**Binding** is the mechanism by which a client determines which server to connect to, based on the service name and version number, and how to connect to it: the IP address and the network protocol needed to set up the connection.

The registry is the system software that makes this possible. The client gives it a service name and version; the registry returns contact information (IP address, port, transport protocol) for the best matching server, where the match can weigh protocol, version number and proximity.

The registry also needs a **naming protocol**. The simplest one requires the client to give the exact service name and version. A more sophisticated one considers synonyms, so a request for a `sum` service could still be answered with the `add` service.

### What does an RPC message contain besides the arguments? Why does XDR send big endian even between two little-endian machines?

#### Message layout

A server can support several programs, versions and procedures, so the arguments alone are not enough. The request carries an RPC header in front of the data, and the server's reply carries the same header back:

```
| transport header (TCP or UDP) | RPC header                                      | data                              |
|                               | service id, procedure id, version, request id   | arguments (request) or result     |
|                               |                                                 | encoded as a byte stream (XDR)    |
```

- The **service id, procedure id and version** tell the server runtime which program, which procedure and which version is being called, and let it reject a version it does not support.
- The **request id** lets repeated requests be recognized when the client retries. The id only identifies a retry: whether the server then discards the duplicate decides between at-least-once and some degree of at-most-once semantics (see the call-semantics spectrum in the Final Exam Review Questions).
- The same header is included in the server's response.
- The **transport header** comes first so the packet can be sent according to TCP or UDP.

The data part need not look like the data in memory. The mapping may be one to one, but what matters is that both sides can decode the agreed standard format.

#### The big-endian tradeoff

XDR converts every value to big endian before transmission and, if needed, back to the receiver's byte order on arrival. When both machines are little endian, the two conversions are pure overhead: neither side needed them. The benefit is that the wire format is fixed in advance, so there is never any ambiguity about the encoding and the endpoints never have to negotiate one. XDR accepts some wasted conversions in exchange for a format nobody has to agree on at run time.

### In SunRPC, what does the developer write, what does `rpcgen` generate, and what does the runtime do? Why is the default generated code not thread-safe, and who frees the memory a call allocates?

#### Division of work

| Party | Responsibility |
|---|---|
| Developer, both sides | Writes the `.x` file, runs it through `rpcgen`, includes the generated `.h` and links with the stub objects. |
| Developer, server | Implements the service procedure, named from the lowercased procedure name plus the version: `square_proc_1_svc` for `SQUARE_PROC` version 1. |
| Developer, client | Writes the application and calls the generated wrapper, `y = square_proc_1(x, ...)`, wherever needed. No sockets, buffers or copies. |
| `rpcgen` | Generates the files listed in the Final Exam Review Questions' SunRPC answer (header, both stubs with the server's `main`, XDR routines). |
| RPC runtime | Called from the stubs; handles everything else: interaction with the operating system, creating sockets, managing connections. |

#### Why the default is not thread-safe

Both the generated wrapper and the runtime keep the result in **statically allocated** data structures. If several threads call the routine concurrently, they share that one result buffer, which is a race. With `-M` the generated wrapper has a different signature and implementation, and the result is no longer in static storage: the caller passes a `square_out *` that says where the result goes. The notes add that the `-M` code allocates memory for the results dynamically. (Inferred: the two fit together because the caller supplies the top-level `square_out` struct, while memory for any data that struct points to is allocated dynamically during the call.)

#### Worked example: return type of `square_proc_1` with and without `-M`

Setup: `square.x` is compiled once with `rpcgen -C` and once with `rpcgen -C -M`. What does `square_proc_1` return in each case?

| Flags | Prototype | Where the result lives | What the return value means |
|---|---|---|---|
| `-C` | `square_out *square_proc_1(square_in *, CLIENT *)` | Statically allocated storage inside the generated code | A pointer to the result |
| `-C -M` | `enum clnt_stat square_proc_1(square_in *, square_out *, CLIENT *)` | Memory the caller supplies through the `square_out *` argument | The status of the RPC call |

**Answer:** `square_out *` with `-C`; `enum clnt_stat` with `-C -M`. The thread-safe version cannot hand back a pointer to a shared static result, so the caller passes its own result location and the return value reports the call status instead. The thread-safe and non-thread-safe versions have different prototypes and return different values.

#### Memory cleanup

`rpcgen` also generates cleanup routines such as `xdr_free`, which frees memory regions allocated by RPC operations. These are typically called from a procedure named `*_freeresult` (for example `square_prog_1_freeresult`). That procedure is user-defined: the developer says which pieces of state to deallocate once the runtime has finished servicing the request, and the runtime calls it automatically after it is done computing the results.

### How is Java Remote Method Invocation (RMI) structured, and how does it differ from RPC?

Java Remote Method Invocation (RMI) is an RPC-like system, also from Sun, for communication among address spaces in JVMs. Java objects interact through method invocations rather than procedure calls, hence the name. As in RPC, both client and server have stubs; the server-side stub is called a **skeleton**.

The RMI runtime is split into two layers:

| Layer | What it does |
|---|---|
| Remote Reference Layer | Common code for reference semantics: unicast (one client, one server) or broadcast (one client, several servers), and return semantics such as *return-first-response* and *return-if-all-match*. |
| Transport Layer | All transport-protocol functionality: TCP, UDP, shared memory, or something else. |

The split exists because reference semantics are implemented the same way whatever the transport. A developer can pick the reference semantics they want or, for something unusual, implement only the Remote Reference Layer and leave the rest of the system unchanged. The lecture covers RMI only for completeness.

### When an RPC call fails with a timeout, what can the runtime conclude about the cause?

#### Worked example: RPC timeout quiz

Setup: an RPC call fails with a timeout. Which cause can the runtime conclude: client packet lost, server packet lost, network link down, server machine down, server process failed, server process overloaded, all of the above, or any of the above?

**Answer:** any of the above. Each listed cause could produce the timeout, and several could happen at once, but a timeout alone does not let the runtime single one out. "All of the above" is possible, since every cause could hypothetically occur together, but the runtime cannot conclude it. This is why RPC systems return a catch-all error instead of a precise diagnosis.

## P4L2

### How does cache coherence work in a distributed file system, and where can a client or server cache file data? How are coherence mechanisms triggered, and what does it mean for periodic updates to act like a lease?

A distributed file system (DFS) that lets clients cache file blocks has the same problem as an SMP: two clients cache the same block, one modifies it and sends the update to the server, and the other must somehow learn that its copy is out of date.

#### Why the SMP solution does not carry over

An SMP keeps caches coherent with write-update or write-invalidate, triggered on every write to a memory location. Doing the same in a DFS would mean propagating every write to every client that caches the file. There are two reasons not to:

- **Cost**: communication in a distributed system has much higher cost and latency than a multiprocessor interconnect, so propagating every write to every caching client may not be realistic.
- **Need**: given how files are actually shared, it may not even be necessary. A DFS instead picks a relaxed file sharing semantics and runs coherence only as often as that semantics requires.

#### When coherence runs, and who drives it

A coherence mechanism can be triggered on demand (whenever a client accesses the file), periodically, or when a client opens the file. Independently, it is either **client-driven**, where the client asks the server whether the file has been updated, or **server-driven**, where the server notifies the clients that have cached the file that their cached state has changed.

The exact choice depends on the file sharing semantics the DFS supports.

#### Periodic updates as a lease

Under periodic updates, one way to view the client's cached copy is as a lease: the client may use the cached data for a bounded time before it has to write back changes or resynchronize. This is not an exclusive lease like a lock; locking is a separate issue. The server can also send periodic invalidation notifications, and once a client receives one it must sync with the most recent version of the file.

Bounding inconsistency in time has a second benefit: fewer conflicting updates accumulate between synchronization points, so the conflicts that do occur are easier to correct.

Because the client does not know when these periods start and end, the file system can export explicit operations: `flush` pushes the client's updates to the server, and `sync` brings the client's state up to date with the server. Local file systems offer the same operations; they are not specific to a DFS.

#### Worked example: file caching quiz

Setup: a DFS with a single file server and many clients. Where can files or file blocks be cached?

| Location | Notes |
|---|---|
| Client memory | In the client's buffer cache, just as a local file system caches blocks read from local disk |
| Client local storage (hard disk, SSD) | Reading a block from local storage may be faster than going over the network to the server |
| Server memory | In the file server's buffer cache |

**Answer:** all three. The server buffer cache is the one whose benefit is least certain, because its usefulness depends on how many clients access the server at the same time and how their requests interleave. With high request interleaving there is little locality across the combined stream of requests from many clients, so the server cache may not help much.

### Can you work through the DFS data structure quiz? What per-file state does a server need for server-driven coherence with session semantics, and why does it differ from Sprite's server state?

#### Worked example: DFS data structure quiz

Setup: a DFS implements file sharing with a server-driven mechanism and session semantics. Which of these belong in the server's per-file data structure: readers, current writer, current writers, version number?

Reason through each requirement:

1. **Server-driven** means the server pushes invalidations to clients. To do that it must know which clients have the file, so it needs the set of **readers** and the set of writers.
2. **Session semantics** makes changes visible only when a session closes and a later client opens the file. Sessions can overlap, and each overlapping session works on its own cached copy, so several clients can be writing the file at once, each to a different version. The server must track **current writers**, plural; a single "current writer" field cannot represent this state.
3. A **version number** tells each client which version it was given, and lets the server tell which clients have been modifying an old version of the file and which the newest one.

| Candidate | Include? | Why |
|---|---|---|
| readers | Yes | Server-driven invalidation needs to know who caches the file |
| current writer | No | Session semantics allows multiple concurrent writers |
| current writers | Yes | Overlapping sessions can each write their own copy |
| version number | Yes | Distinguishes clients working on an old version from those on the newest |

**Answer:** readers, current writers, and version number.

Session semantics does not say what happens when all of those writers close the file. The DFS may make one version the valid one, merge the versions, or raise an error to the clients so they can resolve the conflict.

#### Contrast with Sprite

Sprite's server keeps a single writer, which is enough for Sprite because it disables caching on concurrent write-sharing (in the lecture's framing, another writer opening the file while the current writer still has it open), so overlapping cached writers never exist. (Paper, Nelson et al.: an open by a reader while another client has the file open for writing also counts as concurrent write-sharing, as in the P2-at-t = 4 s example in the Final Exam Review Questions.) The difference comes from the semantics: session semantics lets overlapping writers cache, so the server must track all of them.

### Why might a DFS treat directories differently from regular files?

The design of a file sharing semantics should follow the workload: how often files are shared, how often they are written, and how important a consistent view is for a given type of file. The file system then optimizes for the common case.

Regular files and directories often have different access patterns in locality, file lifetime, size distribution and access frequency, so a DFS may treat them differently:

- It can use one sharing semantics for regular files and another for directories.
- If both use periodic updates, it can use different periods. One argument is that directories are shared more often than the individual files in them, so regular files can be written back less often than directories.

The Network File System (NFS) makes the opposite choice for its periodic checks: by default it checks files every 3 seconds and directories every 30 seconds. Its rationale is that directories are modified less often, and when they are modified the changes are easier to resolve. Both choices start from the workload; they differ in which property of directories they weight.

### How does NFS route a file request from a client application to the server's disk? What is an NFS file handle, and what makes it stale?

#### Request path

NFS came out of Sun, and one reason RPC protocols were developed was to support NFS.

The request passes through the virtual file system (VFS) layer:

```
client application
  -> VFS (same file descriptors and operations as for local files)
       local file?  -> local file system
       remote file? -> NFS client
  -> RPC over the network
  -> NFS server
  -> server's VFS
  -> server's local file system
```

1. The application uses ordinary file descriptors and operations. The VFS layer decides whether the file belongs to a local file system or must go to the NFS client.
2. The NFS client sends the request to the NFS server via RPC.
3. The NFS server turns the request into a normal file system operation and hands it to the server machine's VFS, which passes it to the local file system. To the server's file system, a request from the NFS server looks the same as one from any local application.

Data travels inside the RPC messages: on a `write`, the data to be written is carried in the RPC request from client to server; on a `read`, the data blocks come back as the RPC result, through the NFS client to the application that issued the read.

#### File handles

On an `open`, the NFS server creates a **file handle**: a byte sequence that encodes information about the server machine and about the file. The handle is returned to the client, kept by the NFS client, and passed internally with every later request for that file.

The handle becomes **stale** when the file is deleted or the server machine dies, and using a stale handle produces an error.

#### Worked example: NFS file handle quiz

Setup: a file handle can become stale. Does that mean the file is outdated, the remote server is not responding, the file on the remote server has been removed, or the file has been open for too long?

| Option | Stale handle? | Why |
|---|---|---|
| File is outdated | No | Another client writing the file after the handle was issued is a consistency problem, not a handle problem |
| Remote server not responding | No | That is an RPC layer error, possibly just a network error; it says nothing about the handle |
| File on the remote server removed | Yes | The handle names a file that no longer exists |
| File open too long | No | Some DFSs limit how long a client may keep a file open, but NFS does not |

**Answer:** only "the file on the remote server has been removed."

### How do NFSv3 and NFSv4 differ in server state? What cache consistency does NFS provide, and how do delegation and lease-based locking work?

#### Stateless NFSv3, stateful NFSv4

NFS shows the stateless versus stateful tradeoff in one system:

| | NFSv3 | NFSv4 |
|---|---|---|
| Server design | Stateless | Stateful |
| Caching and locking | No server state to support them, though implementations typically include modules that provide certain stateful functionality | Supported, because the server keeps state |
| Mechanisms built on that state | None in the protocol | Delegation, lease-based locking, share reservation |

#### Consistency: session semantics plus periodic checks

For files that are not accessed concurrently, NFS behaves with session semantics: on `close` all changes are flushed to the server, and on `open` the client checks with the server and updates its cached portions if needed.

As an optimization, NFS also runs periodic checks during a session for changes to the file. These checks break session semantics when multiple clients update the file concurrently, because a client can now see another client's changes in the middle of its own session. The periods are configurable, and the checks can be disabled entirely; the question on directories gives the defaults and their rationale.

#### Delegation

NFSv4 can delegate to a client all rights to manage a file for a given period of time. While the delegation holds, the client does not need the periodic update checks.

#### Lease-based locking

With server-side state, NFS supports locking, and it uses leases to do so:

1. When a client acquires a lock, the server assigns a time period during which the lock is valid.
2. The client must either release the lock within that period or explicitly extend it.
3. If the client fails, the server sees the lease expire and can give the lock to another client.
4. When the failed client recovers, or its network connection returns, it knows its lease has expired and that it no longer holds a valid lock, so it has to redo whatever changes it was making.

The time bound is what makes this work: without it, a lock held by a crashed or partitioned client would block every other client indefinitely. Unlike the lease view of periodic updates in the first question, this lease is exclusive.

NFSv4 also supports a reader/writer lock called **share reservation**, with mechanisms to upgrade from reader to writer and to downgrade from writer to reader.

#### Worked example: NFS cache consistency quiz

Setup: which file sharing semantics does NFS support in its cache consistency mechanisms: UNIX, session, periodic, immutable, or neither?

| Option | Supported? | Why |
|---|---|---|
| UNIX | No | As a distributed system, NFS cannot guarantee that an update is immediately visible to others |
| Session | Not purely | NFS flushes on `close` and checks on `open`, but periodic checks can pick up intermediate updates during a session |
| Periodic | Not purely | Changes still propagate on `close` and are checked on `open`, as in session semantics |
| Immutable | No | NFS allows files to be modified |

**Answer:** neither, by default. NFS has session-like and periodic-like elements, and which it resembles depends on configuration. With the periodic checks disabled, it behaves with session semantics.

## P4L3

### What is distributed shared memory, why build it, and how do hardware and software implementations differ?

Distributed shared memory (DSM) is a service that manages memory across multiple nodes so that applications have the illusion they run on a single shared-memory machine. Each node owns part of the physical memory and serves reads and writes on it, and those reads and writes may originate from any node. Every node also takes part in consistency protocols, so that shared reads and writes are ordered and observed by the other nodes in consistent ways, ideally the way they would be perceived on a real shared-memory machine.

The motivation is cost. A single machine with a large amount of memory can cost hundreds of thousands of dollars; DSM connects many cheap machines and presents them as one large-memory machine. Remote access is slower than local access because of network costs, but careful choices of where data is placed, how it migrates between nodes, and which sharing semantics apply to updates can hide that difference, so applications may not perceive a slowdown.

#### Hardware DSM

Hardware-supported DSM relies on a high-end interconnect.

- The OS on each node believes it has access to a much larger physical memory, and may establish virtual-to-physical mappings that point to physical addresses on other nodes.
- A memory access to a remote location is passed to the NIC, which translates it into an interconnect message sent to the correct remote node.
- The NICs take part in all aspects of memory management, access and consistency, and even support some atomic operations.

The drawback is price: this hardware is expensive, so it is reserved for high-end machines and supercomputing platforms.

#### Software DSM

DSM is therefore often realized in software, which has to:

1. detect whether a memory access is local or remote;
2. create and send messages to the appropriate node;
3. accept messages from other nodes and perform the memory operations they encode;
4. take part in memory sharing and consistency support.

This software can live in the operating system or in a programming language runtime.

| | Hardware DSM | Software DSM |
|---|---|---|
| Who detects remote accesses | The NIC, from physical addresses that map to other nodes | The OS or language runtime |
| Who sends and serves messages | The NIC, as interconnect messages | DSM software on each node |
| Consistency support | NICs, including some atomics | DSM software |
| Cost | Expensive; high-end and supercomputing only | Not limited to high-end machines |

(Paper, Protic et al.: the paper splits implementations into three groups, software, hardware and **hybrid**, and frames the choice as price against performance. Hybrid systems such as Plus handle data replication and migration in software and coherence management in hardware.)

#### Worked example: implementing DSM quiz

According to Protic et al., which task is commonly implemented in software in hybrid (hardware plus software) DSM implementations: prefetch pages, address translation, or triggering invalidations?

| Option | Software in hybrid DSM? | Why |
|---|---|---|
| Prefetch pages | Yes | Every hybrid system in the paper's hybrid DSM section does prefetching in software; whether it helps depends on the application and its access pattern |
| Address translation | No | Concretely defined, so easier to implement with hardware support |
| Triggering invalidations | No | Concretely defined, so easier to implement with hardware support |

**Answer:** prefetch pages.

### What access algorithms can a DSM system support, and which of them need consistency support?

The access algorithm is the pattern of memory accesses the applications above the DSM layer expect to perform.

| Access algorithm | What the DSM layer must do |
|---|---|
| Single reader/single writer (SRSW) | Give the application access to additional, remote memory. There are no consistency or sharing challenges at the DSM layer. |
| Multiple readers/single writer (MRSW) | Beyond locating the right physical memory, keep readers consistent with the one writer. It is a simpler special case of the next row. |
| Multiple readers/multiple writers (MRMW) | Reads must return the most recent value at a location, and all writes must be correctly ordered, so every node sees a consistent view of the distributed state. |

The lesson's design discussion targets MRMW, since solving it also solves MRSW.

(Paper, Protic et al.: the paper treats these as classes of DSM algorithm, each with a typical coherence policy. SRSW algorithms prohibit replication; the central-server and migration-only algorithms fall here. MRSW algorithms, also called read-replication, are usually invalidation-based, since a write must prevent use of stale copies. MRMW, also called full replication, allows replicated copies with read and write permission and often uses write-update protocols, propagating each update to all copies by multicast or broadcast.)

### When access latency is the performance metric, how do migration, replication and caching compare?

The core service of DSM is access, so the core performance metric is **access latency**. Local accesses are faster than remote ones, and each technique below tries to raise the proportion of accesses that are local.

| Technique | What it does | Where it fits | Cost |
|---|---|---|---|
| Migration | Copies the state to the node that needs it; one copy exists at a time | SRSW, where only one node accesses the state at a time | Moving data has overhead; copying a large chunk for a single read or write cannot be amortized. Under MRMW the single copy flips back and forth between competing nodes, so migration can increase access latency. |
| Replication | Copies the state onto multiple nodes, potentially all of them | The general MRMW case | Requires consistency management: writes must be correctly ordered and the most recent copies propagated for up-to-date reads. |
| Caching | Keeps a copy on each node where the state was accessed | Behaves like replication | Same consistency management as replication. |

One way to control the consistency overhead of replication is to limit how many replicas may exist at any time, since that overhead is proportional to the number of replicas.

#### Worked example: DSM performance quiz

If access latency is the primary concern, which techniques suit a DSM design best: migration, caching, replication?

- Migration is fine for SRSW, but with multiple readers and writers pages would be flipped back and forth between nodes, which raises latency for the general problem.
- Caching brings the data to the node that accesses it, which lowers the latency of later operations on that data.
- Replication places copies of the data potentially closer to where it is accessed, which also lowers latency.

**Answer:** caching and replication, not migration. The answer depends on the access algorithm: migration only works for SRSW.

Caveat: with multiple concurrent writes, caching and replication can also bring high overheads. The Sprite file system disabled caching of a file whenever it detected multiple concurrent writers, to avoid repeated invalidations or loss of consistency; a DSM home node can likewise enable or disable caching of a page dynamically.

#### Why SMP-style coherence does not carry over

A DSM system is expected to behave like an SMP, whose hardware triggers write-invalidate or write-update coherence on every single write. In DSM that would mean a network message per write, so the push and pull operations run instead at times the consistency model sets.

### What are the ways to compute a page's manager, and when does a global mapping table pay off?

Beyond the replicated global map from page to manager, the lecture describes two ways to compute the manager from an address or object identifier.

| Method | How the manager is found | Flexibility |
|---|---|---|
| Fixed address bits | Certain bits of the address identify the manager directly | The manager is fixed by that mapping function; changing it means changing the address. |
| Global mapping table | Some bits of the object id, or a hash of the object id, give an index into a global mapping table, whose entry names the manager node | The manager can be changed by updating the table entry. |

The mapping table matters when the original manager fails or the system needs rebalancing: the table entry is pointed at a new manager node, and the object identifier stays the same, so nothing that refers to the object has to change.

### Why do weak consistency models add synchronization points if causal consistency already orders dependent writes?

In the read/write-only models, the memory manager has to infer which updates matter and how to order and propagate them, and it lacks the information to do so precisely.

- If P2 reads m1 and then writes m2, the manager cannot tell whether the value written to m2 was computed from m1 or had nothing to do with it. Causal consistency assumes the worst and forces every processor to see the m1 update before the m2 update, even when there was no real dependency.
- Meanwhile, a later write by P2 to m3 might actually depend on the value read from m1, and the manager cannot tell that case apart from the first.

Causal consistency therefore orders writes that need no ordering and cannot single out the ones that do. Synchronization points let the software state the dependencies itself: the memory system only has to make updates visible at the syncs the program asks for, instead of guessing from reads and writes.

### Can you work through consistency-model quizzes with a single writer, an execution that fails both sequential and causal consistency, and an execution in which the readers never synchronize?

The executions below are minimal timelines that match each quiz's described behavior. Notation: `W(m1)x` writes x to m1 and `R(m1)x` reads x from m1 (the lecture writes W_m1(x) and R_m1(x)); memory starts at 0. The single-ordering test decides only sequential consistency (strict consistency adds the requirement that the ordering be the real-time one); each quiz below applies its own model's rule. Quiz 2 (not sequentially consistent, but causally consistent) is the "Sequential, not allowed" timeline in the Final Exam Review Questions.

#### Worked example: Quiz 1, a single writer under sequential consistency

All updates are made by P1.

```
time ->   t1        t2        t3        t4        t5
P1:       W(m1)x              W(m3)y
P2:                 R(m1)0              R(m1)x    R(m3)y
```

One legal ordering: P2's R(m1)0, W(m1)x, W(m3)y, P2's R(m1)x, P2's R(m3)y. It keeps P1's writes in issue order, and every read returns the value the ordering gives it.

**Answer:** sequentially consistent. Sequential consistency requires one processor's updates to become visible in issue order, and P2 sees m3 = y only after it has already seen m1 = x.

#### Worked example: Quiz 3, failing both sequential and causal consistency

P2 writes y to m2. P1 reads m2, sees y, then writes z to m3. P3 and P4 observe the m2 and m3 updates in opposite orders.

```
time ->   t1        t2        t3        t4        t5
P1:                 R(m2)y    W(m3)z
P2:       W(m2)y
P3:                                     R(m2)y    R(m3)z
P4:                                     R(m3)z    R(m2)0
```

**Sequential.** P3 sees y at m2 and then z at m3, so for P3 the m2 write came first. P4 sees z at m3 while m2 is still 0, so for P4 the m3 write came first. Sequential consistency requires every process to see the same interleaving, so the disagreement alone rules it out. The chain makes the contradiction explicit:

```
W(m2)y  <  P1 R(m2)y    (P1 read y, so the write came before)
P1 R(m2)y  <  W(m3)z    (P1's program order)
W(m3)z  <  P4 R(m3)z    (P4 read z)
P4 R(m3)z  <  P4 R(m2)0 (P4's program order)
P4 R(m2)0  <  W(m2)y    (P4 read 0, so the write came after)
```

The chain returns to W(m2)y, a cycle, so no ordering exists.

**Causal.** P1 read y from m2 before writing z to m3, so z may have been computed from y: W(m2)y and W(m3)z are potentially causally related, and every processor must see the m2 update before the m3 update. P4 sees z and then still reads 0 at m2, which reverses that order.

**Answer:** neither sequentially nor causally consistent. Had the two writes been concurrent, seeing them in reverse orders would be legal under causal consistency; here P1's read before its write makes them causally related.

#### Worked example: Quizzes 4 and 5, no synchronization by the readers

P1 writes and then syncs. P2 and P3 only read, and neither synchronizes.

```
time ->   t1        t2        t3        t4        t5
P1:       W(m1)x    W(m2)y    sync
P2:                                     R(m2)y    R(m1)0
P3:                                     R(m1)x    R(m2)0
```

**Quiz 4, weakly consistent?** Weak consistency guarantees visibility only at synchronization points, and both sides must sync: P1's sync pushes its updates out, but P2 and P3 never sync to pull them in. The DSM makes no guarantee about what they observe, so any order of observed values is allowed. **Answer:** yes.

**Quiz 5, ignoring the syncs, causally consistent?** Causal consistency requires writes from the same processor to be visible everywhere in issue order. P1 wrote m1 before m2, but P2 sees y at m2 and then 0 at m1, so P2 observes P1's writes reordered. **Answer:** no.

The pair shows the trade: an execution in which the readers never sync is trivially weakly consistent, because weak consistency promises a reader nothing until it syncs, while the same reads break causal consistency, which orders each processor's writes without needing any sync.

## P4L4

### How is an internet service typically structured, and what does it mean to scale out a service deployment?

An **internet service** is any service accessible through a web interface; users reach it with web requests issued by their browsers. Most such services are divided into three tiers:

| Tier | Responsibility |
|---|---|
| Presentation | Static content related to the webpage layout |
| Business logic | All business-specific processing, including dynamic, user-specific content |
| Database | Data storage and management |

The tiers need not run as separate processes on separate machines. The Apache Hypertext Transfer Protocol (HTTP) web server, for example, serves the static content and, in the same process, runs PHP: Hypertext Preprocessor (PHP) modules that generate the dynamic content, so one process covers the presentation and business logic tiers.

**Middleware** components connect and coordinate the tiers, providing messaging, service configuration and management, security, accounting, some persistence guarantees, and recovery management. Tiers that run as separate processes communicate through IPC such as RPC or Java RMI, with shared-memory optimizations when the processes share a machine.

A service facing high or variable request rates cannot stay in one process. To **scale out** a deployment is to run the service on more nodes: a multiprocess configuration, potentially spread over multiple nodes, is the easiest way to absorb an increase in the incoming request rate. The front-end load balancer and the homogeneous or heterogeneous layout of the nodes behind it then determine how the added nodes share the work.

#### Worked example: data center quiz

Setup (posed "just for fun"): how many datacenters were there worldwide in 2015, and how much space, in square feet, do they occupy?

**Answer:** the lecture answers with 2011 data, for which definitive figures exist: about 510,000 datacenters occupying about 285.5 million square feet. Current estimates are much higher.

### How do you keep a scaled-out design balanced as the request rate grows, and why can a service not keep scaling out indefinitely?

A homogeneous design just adds more of everything; a heterogeneous one needs an extra step first.

#### Worked example: heterogeneous design quiz

Setup: a toy shop where each worker knows how to build some specific toy (a heterogeneous architecture). The rate of incoming toy orders increases. How do you keep the shop balanced?

| Toy shop | Internet service |
|---|---|
| Workers | Processes |
| Work benches | Server nodes |
| Tools and parts | Storage, the state needed to execute the service |
| Kinds of toys ordered | Request types |

1. Profile what kinds of toys (requests) external users are ordering.
2. Profile what resources each of those request types requires.
3. Only then add workers, work benches and parts (processes, server nodes, storage) of the kinds the profile calls for.

**Answer:** you still add more workers, benches and parts, but only after profiling the request mix and the per-type resource needs.

#### Worked example: scale out limitations quiz

Setup: in the homogeneous toy shop, the manager keeps scaling out as order rates increase, adding workers, work benches and parts. Until when does this work?

**Answer:** not forever. Two limits appear:

- **Management capacity.** A single manager has a limited amount of attention and at some point cannot control any more resources.
- **Physical space.** Only so many staff fit in the shop.

Outsourcing would help, but it is closed if the manager trusts only their own workers.

The internet-service equivalents are the size of the datacenter, which bounds how many resources can be placed there, and the complexity of the management processes, which bounds how many different things can be managed. Running your own software stacks, operating systems and services tightens both constraints. Even with the space and power, an owned-infrastructure company could not have installed, wired and configured thousands of machines in a week, as Animoto (the lecture's example, which grew from about 50 to 3,400 rented instances in one week) needed. Cloud computing emerged to address these limits on scale.

### What does the National Institute of Standards and Technology definition of cloud computing say, and how are cloud resources billed?

#### Worked example: cloud computing definitions quiz

Setup: the National Institute of Standards and Technology (NIST) definition, published October 25, 2011:

> Cloud computing is a model for enabling ubiquitous, convenient, on-demand network access to a shared pool of configurable computing resources (e.g., networks, servers, storage, applications, and services) that can be rapidly provisioned and released with minimal management effort or service provider interaction.

Map the phrases "ubiquitous", "on-demand", "shared pool", "rapidly provisioned" and "minimal management effort" onto the four cloud requirements: elastic resources, fine-grained pricing, professional management, and access through an API.

| Requirement | Phrases from the definition |
|---|---|
| Elastic resources | on-demand, shared pool, rapidly provisioned |
| Fine-grained pricing | none |
| Professionally managed | minimal management effort |
| API-based access | ubiquitous |

**Answer:** every phrase maps to elasticity, management or access, and the pricing row stays blank: nothing in the NIST definition talks about pricing. There is also no solid, well-established definition of cloud computing that the whole community subscribes to; NIST's is one adopted definition.

#### Billing

The goal is fine-grained pricing based on usage, but billing is often not done by raw usage, because the overhead of monitoring at that level of fine-grained control is high. Billing instead follows a discrete step function. Compute resources, for example, may be billed by instance "size": tiny, medium, extra-large. On top of the step function, providers offer different billing and accounting services, and some marketplaces add spot pricing, reservation pricing or other pricing models.

What is rented is virtual: virtual machines, potentially interconnected into virtual clusters, plus storage, not physical machines or disks. Customers reach and configure these resources through APIs that can be web-based, library-based or command line-based, and providers manage them with software stacks such as the open-source OpenStack and VMware's vSphere.

### Why must cloud resources be fungible, and what do performance isolation and privacy guarantees require of a multi-tenant cloud?

#### Fungibility

Fungible resources can easily be repurposed to support different customers with different types of requirements. Without fungibility, the economic opportunity for cloud providers disappears.

Fungibility also works in the customer's favor: it hides the heterogeneity of the provider's own resources, such as different generations or even different types of servers, so users do not have to deal with it.

#### Performance isolation

Performance isolation means a misbehaving tenant cannot wreak havoc on other tenants or on the entire system.

#### Privacy and security in both directions

The privacy and security guarantees run in two directions, not only between tenants:

| Direction | Guarantee |
|---|---|
| Provider toward tenant | The provider must not access or take advantage of the state that an individual tenant manages. |
| Tenant toward platform | The platform must be protected from vulnerabilities within a single tenant, so one tenant cannot affect the entire platform. |

### What layers does a big-data processing service need, and how do the Hadoop stack and the Berkeley Data Analytics Stack provide them?

A cloud platform that offers big-data processing as a service needs, at a minimum, two layers:

- **Data storage layer:** stores and accesses data across many nodes.
- **Data processing layer:** makes it easy to describe applications in a parallel fashion, so the data can be processed across many nodes.

These services often add a **caching layer** that brings data into memory, possibly across the memories of many nodes in the distributed system. Memory access is much faster than going to disk, particularly a disk attached to another node, and repeated cache hits speed up the application. Common additions on top are a language front-end for familiar queries (such as Structured Query Language (SQL) queries), popular analytics and machine learning libraries, and streaming support for data that is continuously generated, both for ingesting input and for continuously updated output.

The two dominant open source stacks, in commercial and research settings, are the Hadoop stack and the Berkeley Data Analytics Stack (BDAS).

| Layer | Hadoop stack | BDAS |
|---|---|---|
| Storage | Hadoop Distributed File System (HDFS) | A data storage layer |
| Caching | none named | An in-memory file system on top of the storage layer |
| Processing | MapReduce | Hadoop MapReduce or Spark |
| Data view and language front-end | HBase tables; Hive translates SQL queries into MapReduce operations | Spark front-ends for SQL queries |
| Analytics and other execution models | R environment; Mahout machine learning algorithms | Spark front-ends for stream processing, graph processing and machine learning |
| Resource management | Yet Another Resource Negotiator (YARN) (named among the cloud enabling technologies, not in the stack figure) | Mesos |

#### Hadoop

- **HDFS** splits large amounts of data and replicates it, so data does not get lost and there are no hot spots.
- **MapReduce** schedules data manipulation operations on specific nodes, ideally so that data does not constantly move from one node to another.
- **HBase** gives a table-like view of the stored data, similar to a database but not a relational representation. **Hive** takes an SQL query and translates it into MapReduce operations over HBase tables on top of the distributed file system.
- **R** describes how data should be processed and analyzed; **Mahout** is a collection of machine learning algorithms. All of these end up as more primitive operations executing on top of the distributed file system.
- Supporting services provide locking and coordination, and streaming of data into the distributed environment.

#### BDAS

BDAS layers an in-memory file system over its storage layer, so the caching layer is part of the stack. Either Hadoop MapReduce or Spark runs on top, and Spark offers front-ends for different execution models: SQL queries, stream processing, graph processing and machine learning.

At the lowest level, **Mesos** is the scheduling framework and resource manager. It partitions resources among different types of frameworks, for example a Hadoop partition, a Spark partition and a Message Passing Interface (MPI) partition. The frameworks coordinate and negotiate among themselves through Mesos, which provides elasticity across frameworks of quite different kinds.
