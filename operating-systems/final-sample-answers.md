---
id: operating-systems-final-sample-answers
title: Sample Final Exam Answers
course: operating-systems
lecture: final-sample-answers
---

# Sample Final Exam Answers

This document holds all 12 sample final exam questions, each one followed by a worked answer. The answers are drawn from the lecture notes. Sizes use B for bytes, and kB, MB, GB, TB and PB for kilobytes, megabytes, gigabytes, terabytes and petabytes. Questions 6 and 8 read them as powers of 2, and Question 12 as powers of 10.

## Question 1: Round-robin scheduling and utilization

On a single central processing unit (CPU) system, consider the following workload and conditions:

- 10 input/output (I/O)-bound tasks and 1 CPU-bound task
- I/O-bound tasks issue an I/O operation once every 1 millisecond (ms) of CPU computing
- I/O operations always take 10 ms to complete
- Context switching overhead is 0.1 ms
- I/O device(s) have infinite capacity to handle concurrent I/O requests
- All tasks are long-running

Answer the following questions (for each question, round to the nearest percent):

1. What is the **CPU utilization** (%) for a round-robin scheduler where the timeslice is 20 ms?
2. What is the **I/O utilization** (%) for a round-robin scheduler where the timeslice is 20 ms?

The original question includes a timeline figure, not reproduced here. Tasks T1 to T10 are the I/O-bound tasks. Each one runs for 1 ms right after the previous one and then does 10 ms of I/O. T11, the CPU-bound task, then runs for 20 ms.

### Answer

1. **CPU utilization = 96%.**
2. **I/O utilization = 64%.**

**Setting up the cycle.** The original figure leaves out the context switches. With the context switches added, one scheduling cycle looks like this:

| Interval (ms) | On the CPU | I/O issued |
|---|---|---|
| 0.0 to 1.0 | T1 | T1's I/O, 1.0 to 11.0 |
| 1.0 to 1.1 | context switch | |
| 1.1 to 2.1 | T2 | T2's I/O, 2.1 to 12.1 |
| ... | ... | ... |
| 9.9 to 10.9 | T10 | T10's I/O, 10.9 to 20.9 |
| 10.9 to 11.0 | context switch | |
| 11.0 to 31.0 | T11 (full 20 ms timeslice) | |
| 31.0 to 31.1 | context switch | |

The cycle then repeats from 31.1 ms.

In general, T*k* runs from 1.1(*k* − 1) to 1.1(*k* − 1) + 1 ms, and its I/O lasts 10 ms from the end of its run.

Under round robin each task gets one turn per cycle, in queue order. Each I/O-bound task runs for 1 ms, issues its I/O and gives up the CPU early. The CPU-bound task uses its whole 20 ms timeslice and is then preempted. A context switch follows every turn, so each cycle has 11 turns and 11 switches:

- I/O-bound turns: 10 × (1 + 0.1) = 11 ms
- CPU-bound turn: 20 + 0.1 = 20.1 ms
- Cycle length: 11 + 20.1 = 31.1 ms

This cycle repeats unchanged. T1's I/O completes at 11.0 ms, long before T1's next turn at 31.1 ms. The last I/O completes at 20.9 ms. No I/O-bound task is ever still waiting on I/O when its turn comes, so the CPU never sits idle and the next cycle starts on time. Round robin has no priorities, so an I/O completion does not preempt T11.

**1. CPU utilization.** Useful CPU time is time spent running tasks, not switching between them.

- Useful time per cycle: 10 × 1 + 20 = 30 ms
- Utilization: 30 / 31.1 = 0.9646, which rounds to **96%**

**2. I/O utilization.** The device has infinite capacity, so it counts as busy whenever at least one request is outstanding. Overlapping requests add no extra busy time.

- First request issued: 1.0 ms (end of T1's run)
- Last request issued: 10.9 ms (end of T10's run, after 10 runs of 1 ms and 9 switches: 10 × 1 + 9 × 0.1 = 10.9)
- Last request completes: 10.9 + 10 = 20.9 ms
- Busy time per cycle: 20.9 − 1.0 = 19.9 ms. The requests overlap without gaps, because each one starts 1.1 ms after the previous one and lasts 10 ms.
- Utilization: 19.9 / 31.1 = 0.6399, which rounds to **64%**

From 20.9 ms to 32.1 ms, where T1 issues its next request, the device is idle while T11 runs and the switches around it happen.

Why it matters: adding up the I/O times (10 × 10 = 100 ms per 31.1 ms cycle) gives over 300%. With infinite capacity, utilization is the time during which at least one request is in flight, not the sum of the request times.

## Question 2: Linux O(1) scheduler priorities and time quanta

For the next four questions, consider a Linux system with the following assumptions:

- uses the **O(1) scheduling algorithm** for time sharing threads
- must assign a time quantum for thread T1 with **priority 110**
- must assign a time quantum for thread T2 with **priority 135**

Provide answers to the following:

1. Which thread has a **"higher"** priority (will be serviced first)?
2. Which thread is assigned a **longer time quantum**?
3. Assume T2 has used its **time quantum without blocking**. What will happen to the value that represents its priority level when T2 gets scheduled again?
   - lower/decrease
   - higher/increase
   - same
4. Assume now that T2 **blocks for I/O before its time quantum expired**. What will happen to the value that represents its priority level when T2 gets scheduled again?
   - lower/decrease
   - higher/increase
   - same

### Answer

1. **T1 (priority 110).**
2. **T1 (priority 110).**
3. **Higher/increase.** The value rises by 5, which would be 140, so it stops at the cap of 139.
4. **Lower/decrease.** The value drops by 5, from 135 to 130.

**Background.** The Linux O(1) scheduler is named for the fact that it adds or selects a task in constant time, however many tasks are in the system. It has 140 priority levels, numbered 0 to 139. A lower number means a higher priority, so 0 is the highest and 139 the lowest. Levels 0 to 99 are for real-time tasks. Levels 100 to 139 are for timesharing tasks, and user processes default to 120. Both T1 (110) and T2 (135) are in the timesharing range.

**Part 1.** Among runnable tasks in the active array, the scheduler runs the one with the highest priority, which is the lowest number. 110 < 135, so T1 is serviced first.

**Part 2.** The O(1) scheduler gives the largest timeslices to high-priority, interactive tasks and the smallest to low-priority, CPU-bound tasks. T1 has the higher priority, so T1 gets the longer time quantum. Low-priority tasks get short slices so that, when they finally run, they do not hold up the higher-priority tasks for long.

**Part 3.** The scheduler adjusts priority based on how long a task slept (idled or waited) during its timeslice:

- more sleep means an interactive task, so the priority is boosted: value − 5
- less sleep means a compute-bound task, so the priority is lowered: value + 5, up to a maximum

T2 used its whole quantum without blocking, which is how a compute-bound task behaves. Its priority is lowered and the number goes up: 135 + 5 = 140, which is past the limit, so the value is capped at 139 (the notes say only "up to a maximum"; 139 is the lowest priority level). Either way, the number increases.

**Part 4.** T2 blocked for I/O before its quantum expired, so it slept during its timeslice. That marks it as interactive. Its priority is boosted and the number goes down: 135 − 5 = 130.

Why it matters: the options ask about the *value*, not the priority. A priority boost makes the number smaller, and a penalty makes it bigger. A common mistake is to explain part 3 as "our priority is raised". The number goes up because the priority goes down.

## Question 3: IPC and CPI on a shared-bus quad-core

Consider a quad-core machine with a single memory module connected to the CPUs via a shared "bus". On this machine, a CPU instruction takes 1 cycle, and a memory instruction takes 4 cycles.

The machine has two hardware counters:

- a counter that measures IPC
- a counter that measures CPI

Answer the following:

1. What does IPC stand for in this context?
2. What does CPI stand for in this context?
3. What is the highest IPC on this machine?
4. What is the highest CPI on this machine?

### Answer

1. **IPC = instructions per cycle.** It is the number of instructions completed per clock cycle. Hardware counters record instructions retired, and IPC is computed from that count. A compute-bound thread has an IPC near 1. A memory-bound thread, stalled on memory, has an IPC well below 1.

2. **CPI = cycles per instruction.** It is the reciprocal of IPC: the number of cycles needed to complete one instruction. Fedorova's paper, covered in the scheduling lecture, proposes CPI as the scheduling signal. A compute-bound thread has a CPI of about 1; a memory-bound thread has a high CPI.

3. **Highest IPC = 4.** All four cores run pure CPU instructions, and each completes one instruction per cycle:

   ```
   IPC per core = 1 instruction / 1 cycle = 1
   machine IPC  = 4 cores x 1             = 4
   ```

   This matches the lecture's four-core experiment, where the maximum IPC is 4.

4. **Highest CPI = 16.** All four cores issue memory instructions at the same time. There is one memory module behind one shared bus, and the bus carries one memory reference at a time, so the four 4-cycle references are served one after another. The core served last waits for the other three:

   ```
   wait for the other 3 references = 3 x 4 = 12 cycles
   its own reference               =         4 cycles
   cycles to finish 1 instruction  = 12 + 4 = 16 cycles  ->  CPI = 16
   ```

   The same 16 holds in steady state: if every core issues only memory instructions and the bus takes turns fairly, each core gets the bus once every 4 × 4 = 16 cycles, so every core runs at CPI 16.

   Without contention a memory-bound core would see a CPI of 4. The bus supplies the extra factor of 4. The lecture does not compute this number; the answer combines the 4-cycle memory access with the synchronization lecture's point that a shared bus serves one memory reference at a time.

   CPI is a per-core figure and does not add across cores. In this worst case the whole machine completes 4 instructions every 16 cycles, an aggregate IPC of 4 / 16 = 0.25.

Why it matters: summing four per-core CPIs of 4 also gives 16 here, but for the wrong reason: CPI does not add across cores. The 16 comes from one core waiting behind three other 4-cycle references serialized on the shared bus, and the same worst case gives each core an IPC of 1/16 and the machine an aggregate IPC of 4/16 = 0.25.

## Question 4: Spin or block on a locked mutex

In a multi-processor system, a thread is trying to acquire a locked mutex.

1. Should the thread spin until the mutex is released or block?
2. Why might it be better to spin in some instances?
3. What if this were a uniprocessor system?

### Answer

1. **Spin if the owner is running on another CPU and the critical section is short; otherwise block.** Block if the owner is not running (preempted or blocked) or the critical section is long. A mutex that makes this choice at run time is an **adaptive mutex** (Solaris).
2. **Blocking has a fixed cost of two context switches.** The thread is queued on the mutex, the CPU switches to another thread, and later the CPU switches back when the mutex is freed. If the owner will release the mutex sooner than that, spinning gets the lock earlier and wastes fewer cycles.
3. **On a uniprocessor, block.** Spinning never helps. The owner cannot run while the waiter holds the only CPU, so the mutex cannot be released during the spin. Spinning burns the rest of the waiter's timeslice and delays the owner's release.

Working:

- **Part 1.** The lecture example: T1 holds the mutex and runs on one CPU, and T4 on another CPU wants it. Normally T4 is put on the mutex's wait queue. On a multiprocessor, T1 may already have released the mutex by the time T4 is queued. So the waiter may do better to spin than to queue. To decide, the mutex records who owns it, and the waiter checks whether that owner is running on a CPU. If it is, the waiter spins. If the owner is not running, the waiter blocks, because the mutex cannot be released until the owner is scheduled again. The lecture also names critical-section length as an input (spin if short, block if long). The Solaris paper (Eykholt et al.) bases the decision only on whether the owner is running. Short hold times are the paper's working assumption, not a measured value.
- **Part 2.** Blocking costs two context switches (away and back), plus cache misses when the woken thread runs again on a cold cache. The threads lecture gives a rule of thumb for I/O waits: switching away pays off only when the wait `t_idle > 2 * t_ctx_switch`. Applied to a lock, if the expected wait for the mutex is shorter than two context switches, spinning is cheaper than blocking.
- **Part 3.** With one CPU there is no "owner running in parallel" case, which is the only case where spinning pays off. Adaptive mutexes only make sense on multiprocessors. Per Eykholt et al., on a uniprocessor the Solaris adaptive mutex always sleeps.

Why it matters: the decision depends on whether the owner is running on a *different* CPU. If the owner shares the waiter's CPU, the owner cannot run while the waiter spins, so spinning is the wrong choice in that case.

## Question 5: Exponential backoff delay vs. test-and-test-and-set spinlock

For the following question, consider a multi-processor with write-invalidated cache coherence.

Determine whether the use of a **dynamic (exponential backoff) delay**:

```c
spinlock_lock(int *lock) {
    while ((*lock == BUSY) || (test_and_set(lock) == BUSY)) {
        delay();
    }
}
```

has the **same**, **better**, or **worse performance** than a **test-and-test-and-set ("spin on read") lock**:

```c
// test (cache), test_and_set (Mm)
// spins on cache (lock == BUSY)
// atomic if freed (test_and_set)
spinlock_lock (int *lock) {
    while ((*lock == BUSY) || (test_and_set(lock) == BUSY))
        ;
}
```

Make a performance comparison using each of the following metrics:

1. Latency
2. Delay
3. Contention

### Answer

**Latency: same. Delay: worse. Contention: better.**

The lecture defines the three metrics as follows:

- **Latency**: the time for a thread to acquire a lock that is already free.
- **Delay** (waiting time): the time from the moment a held lock is released until a spinning thread stops spinning and acquires it.
- **Contention**: traffic on the shared bus or interconnect, from the atomic memory references and from the cache coherence messages they trigger.

The two locks share the same loop condition. The only difference is the `delay()` call in the loop body. The body runs once per failed iteration: when the cached read finds the lock busy, or when the lock looked free but `test_and_set` lost the race. This is the lecture's "delay after each memory reference" variant, not the variant that delays only after noticing a release.

1. **Latency: the same.** If the lock is free on arrival, both locks do the same two steps: read the lock (bringing it into the cache), see it free, then run one `test_and_set`, which succeeds. The loop body never runs, so `delay()` is never called.
2. **Delay: worse.** A waiting thread under backoff is often inside `delay()` when the holder releases the lock. It cannot notice the release until the delay ends, so the freed lock can sit idle. The spin-on-read thread rereads its cached copy continuously and sees the release almost immediately. Exponential backoff makes this worse over time: each failed attempt lengthens the delay range. This variant delays after every reference. If its delay range also grows each time a waiter reads the lock as busy, a long critical section keeps lengthening the waiters' delays even though contention has not increased. Under low contention, that waiting is wasted time.
3. **Contention: better.** With write-invalidate coherence, the spin-on-read lock is the worst case on release. Every waiter's cached copy is invalidated at the same moment; all waiters re-fetch it from memory; many see it free and issue `test_and_set`. Only one succeeds, but every `test_and_set` is an atomic that goes to memory and invalidates every cached copy again, including copies held by threads that had already seen the lock as busy. With N processors that is O(N^2) memory references per release. With random, growing delays, the waiters wake at different times. By the time most of them recheck, another thread already holds the lock and they read it as busy, so fewer doomed `test_and_set` calls run and fewer invalidations are generated.

This matches the measurements the lecture shows from the Anderson paper (Sequent Symmetry, 20 processors, write-invalidate): under high load, spin-on-read had the highest overhead of the locks plotted, and the delay locks did better. Under light load, spin-on-read did well because of its low latency.

Why it matters: the conflicting-metrics quiz in the same lecture predicts this pattern. Reducing contention conflicts with reducing delay, so a lock that adds waiting to cut bus traffic is expected to lose on delay. Latency is a separate case: it covers only a free lock, where `delay()` never runs.

## Question 6: Page table entries for 4 kB and 2 MB pages

Consider a 32-bit (x86) platform running Linux that uses a single-level page table. What are the maximum number of page table entries when the following page sizes are used?

1. regular (4 kB) pages?
2. large (2 MB) pages?

### Answer

1. **2^20 = 1,048,576 entries.**
2. **2^11 = 2,048 entries.**

A single-level (flat) page table has one entry for every virtual page number (VPN) in the address space, whether the process uses that page or not. The maximum number of entries is therefore the size of the virtual address space divided by the page size. Put another way, it is 2 raised to the number of address bits left after the offset.

A 32-bit address gives 2^32 bytes (4 GB) of virtual address space.

**1. Regular 4 kB pages**

- Page size: 4 kB = 2^2 × 2^10 = 2^12 bytes, so the offset is 12 bits.
- VPN bits: 32 − 12 = 20.
- Entries: 2^32 / 2^12 = 2^20 = 1,048,576.

**2. Large 2 MB pages**

- Page size: 2 MB = 2^1 × 2^20 = 2^21 bytes, so the offset is 21 bits.
- VPN bits: 32 − 21 = 11.
- Entries: 2^32 / 2^21 = 2^11 = 2,048.

Check: the lecture notes say large pages shrink the page table by a factor of 512 compared with 4 kB pages. 2^20 / 512 = 2^20 / 2^9 = 2^11 = 2,048, which matches.

The question asks for the number of entries, not the table's size in bytes. Under the lecture's 4-byte-entry assumption, the tables would take 2^20 × 4 B = 4 MB and 2^11 × 4 B = 8 kB.

Why it matters: 2 MB is 2^21 bytes, not 2^20, so the offset is 21 bits. Using 20 bits gives 4,096 entries, which is wrong by a factor of 2.

## Question 7: PIO and sending a network packet

Answer the following questions about PIO:

1. Considering I/O devices, what does PIO stand for?
2. List the steps performed by the operating system (OS) or process running on the CPU when sending a network packet using PIO.

### Answer

1. **PIO stands for programmed I/O.** The CPU drives the device directly by writing its command registers and reading or writing its data registers. It needs no extra hardware beyond a basic interconnect such as Peripheral Component Interconnect (PCI).
2. **Write the command register, then copy the packet into the data registers, repeating until it is all sent.** First, the CPU writes a transmit command to the device's command register. Second, it copies the packet into the device's data registers. It repeats the copy until the whole packet has been sent.

Working:

A device exposes three kinds of control registers to the CPU:

- **command registers**, which the CPU uses to control the device
- **data registers**, which the CPU uses to move data into and out of the device
- **status registers**, which tell the CPU what is happening on the device

With PIO, the CPU does all the work itself through these registers. The steps for transmitting a packet on a network interface card (NIC) are:

1. **Write the command.** The CPU stores a command into the NIC's command register. The command tells the NIC to transmit the data the CPU is about to supply.
2. **Copy the data.** The CPU stores the next chunk of the packet into the NIC's data registers.
3. **Repeat step 2** until every byte of the packet has been copied.

Each of these accesses is one CPU store instruction. The lecture gives a 1500 B packet and 8 B data registers as an example:

- command register: 1 access
- data registers: ceil(1500 / 8) = ceil(187.5) = 188 accesses
- total: 1 + 188 = **189 CPU store instructions** for one packet

Compare direct memory access (DMA). With DMA the CPU still writes the command register, but it then configures a DMA controller once with the buffer's memory address and size, and the controller moves the data. That is 1 command access plus 1 DMA configuration. A DMA configuration costs more cycles than a single store, so PIO remains the cheaper choice for small transfers.

Why it matters: in PIO the CPU itself copies every byte, one register-width chunk at a time, so the cost grows with packet size. Do not credit a DMA controller with the data movement.

## Question 8: inode maximum file size

Assume an inode has the following structure:

The inode holds metadata fields (mode, link count, user ID, group ID, file size, times), followed by:

- 12 direct block pointers (the addresses of the first 12 disk blocks)
- 1 single indirect pointer
- 1 double indirect pointer
- 1 triple indirect pointer

Also assume that each block pointer element is 4 bytes.

If a block on the disk is 4 kB, then what is the maximum file size that can be supported by this inode structure?

### Answer

**About 4 TB: (12 + 1024 + 1024^2 + 1024^3) × 4 kB = 4,402,345,721,856 bytes, which is 4 TB plus about 4 GB, in binary units.**

Sizes here are binary, as in the lecture notes: 1 kB = 2^10 bytes, 1 MB = 2^20, 1 GB = 2^30 and 1 TB = 2^40 bytes, so a 4 kB block is 4096 bytes.

1. Pointers per block: 4096 B / 4 B = 1024 pointers.
2. Blocks each part of the inode can address:
   - 12 direct pointers: 12 blocks.
   - Single indirect: one block of pointers, so 1024 blocks.
   - Double indirect: a block of 1024 single indirect pointers, so 1024 × 1024 = 1,048,576 blocks.
   - Triple indirect: a block of 1024 double indirect pointers, so 1024^3 = 1,073,741,824 blocks.
3. Total blocks: 12 + 1024 + 1,048,576 + 1,073,741,824 = 1,074,791,436 blocks.
4. Bytes per part:
   - Direct: 12 × 4 kB = 48 kB (49,152 B)
   - Single indirect: 1024 × 4 kB = 4 MB (4,194,304 B)
   - Double indirect: 1024^2 × 4 kB = 4 GB (4,294,967,296 B)
   - Triple indirect: 1024^3 × 4 kB = 4 TB (4,398,046,511,104 B)
5. Sum: 4,402,345,721,856 bytes, about 4 TB.

The triple indirect pointer holds almost all of the capacity. The other three parts together add less than 0.1%.

Why it matters: the common trap is multiplying by 4 bytes, the pointer size, instead of 4 kB, the block size. A pointer locates a block; each data block holds 4 kB of file content.

## Question 9: Variable-length array as a C struct

A remote procedure call (RPC) routine `get_coordinates()` returns the N-dimensional coordinates of a data point, where each coordinate is an integer. Write the elements of the C data structure that corresponds to the 3D coordinates of a data point.

```c
struct coordinates
{
    int len;
    int *val;
};
```

### Answer

**`len = 3`, and `val` points to a buffer of three integers holding the x, y and z coordinates.**

The number of dimensions N is not fixed, so in the interface file the result is a variable-length array in eXternal Data Representation (XDR), the interface definition language SunRPC uses. It is written with angle brackets, for example:

```
/* XDR, in the .x interface file */
typedef int coordinates<>;   /* no maximum given; <N> would set one */
```

`rpcgen` compiles a variable-length array into a C struct with two fields:

- `len`: the actual number of elements in the array (here 3, one per dimension).
- `val`: a pointer to the memory where the elements are stored (here three `int`s).

For a point at (x, y, z) = (4, 7, 2), the filled-in structure is:

```c
int point[3] = {4, 7, 2};

struct coordinates c;
c.len = 3;          /* three dimensions */
c.val = point;      /* address of the three ints */
```

The sender sets `len` and points `val` at the data. On the wire the array travels as the length followed by the elements; the pointer itself is not sent. The receiver reads the first 4 bytes to get the length, allocates `len * sizeof(int)` bytes, copies the elements in, and sets its own `val` to that buffer.

Sizes for the 3D case, on a 32-bit machine:

- In memory: 4 bytes (`len`) + 4 bytes (`val` pointer) + 3 × 4 bytes (the ints) = 20 bytes.
- On the wire: 4 bytes (length) + 3 × 4 bytes (the ints) = 16 bytes, no padding needed.

The lecture names the fields `len` and `val`. Actual `rpcgen` output prefixes them with the type name and makes the length unsigned, for example `u_int coordinates_len; int *coordinates_val;`. The meaning is the same.

Why it matters: `len` counts elements, not bytes. For three ints it is 3, not 12. The number in `<N>` is only the maximum.

## Question 10: File-sharing semantics in distributed file systems

Consider the following timeline where '`f`' is a distributed shared file and P1 and P2 are processes:

The timeline (each `t` labels a 1 s interval; the operation runs inside that interval):

| Interval | P1 | P2 |
|---|---|---|
| t = 1s | `open(f, 'w')` | |
| t = 2s | `write(f, 'b')` | |
| t = 3s | | `open(f, 'r')` |
| t = 4s | | `read(f)` |
| t = 5s | `close(f)` | |

Other assumptions:

- '`t`' represents the time intervals in which functions execute
- the '`w`' flag means write/append
- the '`r`' flag means read
- the original content of '`f`' was "`a`"
- the `read()` function returns the entire contents of the file

For each of the following distributed file system (DFS) semantics, what will P2 read (the contents of '`f`') at `t = 4s`?

1. UNIX semantics
2. Network File System (NFS) semantics
3. Sprite semantics

### Answer

**UNIX: "ab". NFS: "a". Sprite: "ab".**

This assumes P1 and P2 run on different client machines. If they shared a machine, they would share one buffer cache and all three answers would be "ab". Because `'w'` means append, P1's write turns "a" into "ab".

1. **UNIX semantics: "ab".** Every write is visible to every other process the moment it completes. P1's `write(f, 'b')` finished in interval 2, before P2's `read` in interval 4, so P2 sees "ab".

2. **NFS semantics: "a".** NFS uses session semantics plus periodic checks (default 3 s for files, 30 s for directories). The notes state the session rule for files not accessed concurrently. Here P1 and P2 overlap, but only P1 writes, so the same reasoning applies.
   - Session semantics: a client flushes its changes to the server on `close` and checks the server for a newer version on `open`.
   - P1 is still inside its session. It does not call `close` until interval 5, so the 'b' is sitting in P1's client cache and the server still holds "a".
   - P2's `open` in interval 3 checks the server and gets "a".
   - P2's `read` in interval 4 comes 1 s after that `open`. If the 3 s period counts from that fetch (the notes do not say when it starts), no periodic check has run yet, so P2 reads its cached "a".
   - The answer assumes P1's client keeps the 'b' until `close`, which is the session rule. The notes give NFS's 3 s period to checks, not to write-backs. If P1's client did write 'b' back before P2's `open` in interval 3, that `open` would fetch "ab". A write-back after the `open` would not change the answer.

3. **Sprite semantics: "ab".** In Sprite, every `open` goes through the server, and closing a file does not trigger a write-back. Dirty blocks are written back once they have gone 30 s without being modified.
   - When P2 opens `f` in interval 3, another client, P1, is writing it. The lecture says the server then contacts the writer and collects its dirty blocks. (The Sprite paper calls one writer plus any other opener concurrent write-sharing.)
   - The server tells P1 to write back its dirty blocks, so the 'b' reaches the server before P2's `open` returns. Per the paper, the server also marks `f` not cacheable, so every client's accesses to `f` go to the server from then on. The lecture disables caching only when several clients write concurrently, so under its rules P2 would cache `f`.
   - Either way, P2's `read` in interval 4 returns "ab": from the server under the paper's rule, or from P2's cache, filled with "ab" at `open`, under the lecture's.

Why it matters: Sprite does not write back on `close`, but that does not mean P2 misses the write. The server pulls the dirty blocks from the writer when P2 calls `open`. NFS waits for `close`, so it gives P2 the old "a".

## Question 11: Causal consistency in distributed shared memory

Consider the following sequence of operations by processors `P1`, `P2`, and `P3`, which occurred in a distributed shared memory system:

The timeline: There are five time intervals from left to right, and a dash means the processor does nothing in that interval:

| Processor | t1 | t2 | t3 | t4 | t5 |
|---|---|---|---|---|---|
| P1 | `W(m1)1` | `R(m1)2` | `W(m1)3` | - | - |
| P2 | `W(m1)2` | `R(m1)1` | `W(m1)4` | `R(m1)4` | `R(m1)3` |
| P3 | - | - | - | `R(m1)3` | `R(m1)2` |

**Notation**

- `R(m1)X`: the value `X` was read from memory location `m1` (this does not indicate where it was stored).
- `W(m1)Y`: the value `Y` was written to memory location `m1`.
- The original exam figure writes these as R_m1(X) and W_m1(Y).
- Initially all memory is set to 0.

**Answer the following questions:**

1. Name all processors (`P1`, `P2`, or `P3`) that observe causally consistent reads.
2. Is this execution causally consistent?

### Answer

1. **P1 and P2.** P3 does not.
2. **No.** P3 reads 3 and then 2. `W(m1)2` causally precedes `W(m1)3` because P1 read 2 before it wrote 3. P3 therefore sees two causally related writes in reverse order.

**The rule (from the lecture notes).** Causal consistency requires every process to see writes that may be causally related in the same order. Two writes are causally related when one process writes after reading the other write's value, or when one process issues both writes (program order). Writes that are not related this way are concurrent, and different processes may see concurrent writes in different orders. In the standard definition the relation is also transitive: if A causally precedes B (A → B) and B → C, then A → C.

**Step 1: find the causal relationships between the writes.**

- `W(m1)1` (P1) and `W(m1)2` (P2) both happen in t1. Neither process has read anything yet, so the two writes are **concurrent**.
- `W(m1)3` (P1): P1 wrote 1, then read 2, then wrote 3. So `W(m1)1` → `W(m1)3` by program order, and `W(m1)2` → `W(m1)3` because 3 was written after 2 was read.
- `W(m1)4` (P2): P2 wrote 2, then read 1, then wrote 4. So `W(m1)2` → `W(m1)4` by program order, and `W(m1)1` → `W(m1)4` because 4 was written after 1 was read.
- `W(m1)3` and `W(m1)4`: P1 never read 4 before writing 3, and P2 never read 3 before writing 4. They are **concurrent**.

**Step 2: check each processor's reads against those relationships.**

- **P1** sees 1 (its own write), then 2. `W(m1)1` and `W(m1)2` are concurrent, so either order is allowed. **Consistent.**
- **P2** sees 2 (its own write), then 1, then 4 (its own write), then 3.
  - 2 then 1: these writes are concurrent, so the order is allowed.
  - 4 then 3: these writes are concurrent, so the order is allowed.
  - 3 comes after both 1 and 2, which is what `W(m1)1` → `W(m1)3` and `W(m1)2` → `W(m1)3` require. 4 comes after both 1 and 2, which is what `W(m1)1` → `W(m1)4` and `W(m1)2` → `W(m1)4` require.
  - **Consistent.**
- **P3** sees 3, then 2. Reading 2 after 3 means P3 applied `W(m1)2` after `W(m1)3`. Step 1 showed `W(m1)2` → `W(m1)3`. **Not consistent.**

A single processor's violation is enough to make the whole execution not causally consistent.

Why it matters: a common mistake is to say `W(m1)3` and `W(m1)4` are causally related through `R(m1)2`. They are not. Neither of their writers read the other's value, so they are concurrent, and P2 is allowed to read 4 before 3. The violation is P3 seeing 2 after 3, because `W(m1)2` → `W(m1)3`.

## Question 12: Image store, replication vs. partitioning

You are designing the new image datastore for an application that stores users' images (like Picasa). The new design must consider the following scale:

- The current application has 30 million users
- Each user has on average 2,000 photos
- Each photo is on average 500 kB
- Requests are evenly distributed across all images

Answer the following:

1. Would you use replication or partitioning as a mechanism to ensure high responsiveness of the image store?
2. If you have 10 server machines at your disposal, and one of them crashes, what's the percentage of requests that the image store will not be able to respond to, if any?

### Answer

**1. Partitioning. 2. 10% of requests, assuming pure partitioning with no replicas.**

**Data size.** Treat 500 kB as 500 × 10^3 bytes and 1 PB as 10^15 bytes (decimal here, unlike Questions 6 and 8). A pebibyte (PiB) is 2^50 bytes:

```
photos = 3 x 10^7 users x 2 x 10^3 photos/user = 6 x 10^10 photos
bytes  = 6 x 10^10 photos x 5 x 10^5 bytes/photo = 3 x 10^16 bytes
       = 30 PB   ~ 26.6 PiB
```

**Part 1: partitioning.** Under replication every server keeps a full copy of the data. That means 30 PB on each machine, and adding a machine adds no storage. Under partitioning each server keeps a disjoint subset of the images. The store's capacity grows with the number of servers. Replication would spread requests across replicas, but only if every server can hold a full 30 PB copy, which is not practical. With partitioning each of the 10 servers holds 3 PB, and the distributed file systems notes say a server that holds fewer files can respond to requests for them more quickly. Writes are also simpler, because each image lives on exactly one machine and there are no replicas to keep consistent. The cost is that a failed partition's images become unavailable, and a heavily requested image can turn its server into a hotspot. Here requests are evenly spread across images, which rules out the hotspot problem. If availability matters as well, partition first, then replicate each partition.

**Part 2: 10%.** With pure partitioning over 10 servers, each server holds 1/10 of the images (3 PB each):

```
fraction lost = images only on the failed server / all images = 1 / 10
requests lost = 1/10 x 100% = 10%   (requests are spread evenly over images)
```

If each partition were also replicated on a second server, the surviving replica would serve those images and no requests would fail (0%).

Why it matters: the 10% answer depends on two conditions, that the store is purely partitioned and that requests are spread evenly across images. With replicated partitions the answer is 0%. With skewed access the loss equals the share of requests that go to the failed server's images, not 1/10.

