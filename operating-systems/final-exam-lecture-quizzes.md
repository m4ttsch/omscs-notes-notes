---
id: operating-systems-final-exam-lecture-quizzes
title: Final Exam Lecture Quizzes
course: operating-systems
lecture: final-exam-lecture-quizzes
---

# Final Exam Lecture Quizzes

This document holds every in-lecture quiz from the final's lectures (P3L1 through P4L4, that is, Part 3 Lesson 1 through Part 4 Lesson 4), each with its answer and an explanation. The answers are drawn from the lecture notes.

## P3L1 Scheduling

### Quiz: SJF Performance

**Question**

Shortest job first (SJF) schedules three tasks: T1 and T3 each take 1 second, and T2 takes 10 seconds. There is no preemption, the execution times are known, and all three tasks are in the system at time 0. Compute the throughput, the average completion time and the average wait time.

**Answer**

**Throughput 0.25 tasks/s, average completion time 5 s, average wait time 1 s.**

**Explanation**

SJF runs tasks in order of execution time and breaks ties arbitrarily. The order is T1, T3, T2. T3, T1, T2 gives the same metrics.

| Task | Start (s) | Finish (s) |
|---|---|---|
| T1 | 0 | 1 |
| T3 | 1 | 2 |
| T2 | 2 | 12 |

```
throughput         = 3 tasks / 12 s          = 0.25 tasks/s
average completion = (1 + 2 + 12) / 3 = 15/3 = 5 s
average wait       = (0 + 1 + 2) / 3  = 3/3  = 1 s
```

For comparison, first come first serve (FCFS) runs the same tasks in arrival order T1, T2, T3. Its average completion is (1 + 11 + 12) / 3 = 8 s and its average wait is (0 + 1 + 11) / 3 = 4 s. Throughput stays the same because the total work is still 12 s. SJF improves completion and wait time by running the short jobs before the long one.

### Quiz: Preemptive Scheduling

**Question**

An operating system (OS) scheduler uses a priority-based algorithm with preemption. The priorities are P3 < P2 < P1, so P1 is the highest. T3 arrives at time 0 and needs 4 seconds, T2 arrives at time 3 and needs 4 seconds, and T1 arrives at time 5 and needs 3 seconds. What are the finishing times of the three tasks?

**Answer**

**T1 = 8 s, T2 = 10 s, T3 = 11 s.**

**Explanation**

The highest-priority runnable task always runs. A higher-priority arrival preempts the running task immediately.

| Interval (s) | Running | Event | Work left after the interval |
|---|---|---|---|
| 0 to 3 | T3 | T3 is the only task in the system | T3: 4 - 3 = 1 |
| 3 to 5 | T2 | T2 arrives and preempts T3 | T2: 4 - 2 = 2, T3: 1 |
| 5 to 8 | T1 | T1 arrives and preempts T2; runs its 3 s | T1: 0, finishes at 8 |
| 8 to 10 | T2 | highest-priority remaining task; runs its last 2 s | T2: 0, finishes at 10 |
| 10 to 11 | T3 | last task; runs its last 1 s | T3: 0, finishes at 11 |

Each arrival outranks the running task, so each one preempts at once. The preempted tasks then resume in priority order, not arrival order.

### Quiz: Timeslice

**Question**

A single central processing unit (CPU) system runs 10 input/output (I/O) bound tasks and 1 CPU bound task. Each I/O bound task issues an I/O operation after every 1 ms of CPU compute time, and each I/O operation takes 10 ms to complete. The context switching overhead is 0.1 ms, and all tasks are long running. What is the CPU utilization, rounded to the nearest percent, for a round robin scheduler with a 1 ms timeslice? With a 10 ms timeslice?

**Answer**

**1 ms timeslice: 91%. 10 ms timeslice: 95%.**

**Explanation**

CPU utilization = useful CPU time / total time. Total time is the useful time plus the context switch overhead. Every run on the CPU is followed by one 0.1 ms context switch.

With a 1 ms timeslice, something gives up the CPU every 1 ms. Either an I/O bound task stops to issue its I/O, or the timer preempts the CPU bound task. Each 1 ms of useful work therefore costs 1 + 0.1 = 1.1 ms.

```
utilization = 1 / 1.1 = 0.909  ~ 91%
```

With a 10 ms timeslice, each round runs every task once. Each of the 10 I/O bound tasks runs 1 ms and then blocks on its I/O. The CPU bound task then runs its full 10 ms timeslice.

```
useful time = 10 x 1 + 10                 = 20 ms
total time  = 10 x (1 + 0.1) + (10 + 0.1) = 11 + 10.1 = 21.1 ms
utilization = 20 / 21.1 = 0.948  ~ 95%
```

For CPU utilization, the larger timeslice is better because it favors the CPU bound task. For the I/O device, the smaller timeslice is better. The notes say the device cannot do anything while the CPU bound task runs for its full 10 ms.

Source conflict: worked example 4 in the Final Exam Review Questions document treats the I/Os issued just before the CPU bound slice as still in flight, so the device is busy from 1.0 ms to 20.9 ms of each 21.1 ms round (19.9 / 21.1, about 94% I/O utilization). This doc follows the notes, which say the device is idle during the CPU bound task's 10 ms. Both sources give the same CPU utilization figures.

### Quiz: Linux Schedulers

**Question**

What was the main reason the Linux O(1) scheduler was replaced by the completely fair scheduler (CFS)?

- Scheduling tasks under high loads took an unpredictable amount of time.
- Low priority tasks could wait indefinitely and starve.
- Interactive tasks could wait unpredictable amounts of time to be scheduled to run.

**Answer**

**Interactive tasks could wait unpredictable amounts of time to be scheduled to run.**

**Explanation**

- Unpredictable scheduling time under high load: incorrect. The O(1) scheduler selects and enqueues a task in constant time regardless of load, which is where its name comes from.
- Low priority tasks could starve: partly correct, but not the main reason. While higher priority tasks kept arriving, low priority tasks could wait an unpredictable amount of time, possibly forever.
- Interactive tasks could wait unpredictable amounts of time: correct. Workloads were becoming more interactive, such as voice calls over Skype, movie streaming and gaming, and they needed predictable scheduling. In the O(1) scheduler, a task that used up its timeslice moved from the active array to the expired array. It could not run again until every task in the active array had used up its timeslice and the two arrays swapped. That wait caused jitter.

Linus Torvalds long resisted a scheduler built for small interactive tasks, because Linux was a general purpose OS. Once general purpose workloads themselves changed, Linux needed a scheduler that met their needs. CFS did, and it has been the default scheduler for non-realtime tasks since Linux 2.6.23.

## P3L2 Memory Management

### Quiz: Multi-level page tables

**Question**

A process uses 12-bit virtual addresses. Only the first 2 kilobytes (KB) and the last 1KB of its address space are allocated. The offset is 6 bits.

1. With a single-level page table, how many entries does the page table need?
2. With a two-level page table whose address is split into a 2-bit outer index, a 4-bit inner index and the 6-bit offset, how many inner page-table entries are needed (the lecture does not count the 4-entry outer directory)?

**Answer**

**Single-level: 64 entries. Two-level: 48 entries (a 25% reduction).**

**Explanation**

The address space is 2^12 bytes = 4KB. A 6-bit offset means each page is 2^6 = 64 bytes.

The virtual page number (VPN) is the part of the address that indexes the page table.

Single-level table:

```
VPN bits     = 12 - 6 = 6
entries      = 2^6    = 64
```

A flat table needs one entry for every VPN, whether or not the process uses that page, so it needs 64 entries regardless of the allocation.

Two-level table:

```
outer entries          = 2^2        = 4
coverage of one outer  = 2^(4 + 6)  = 1KB
outer entry 0: 0KB-1KB  allocated (first 2KB)   -> inner table needed
outer entry 1: 1KB-2KB  allocated (first 2KB)   -> inner table needed
outer entry 2: 2KB-3KB  not allocated           -> no inner table
outer entry 3: 3KB-4KB  allocated (last 1KB)    -> inner table needed
entries per inner table = 2^4 = 16
total                   = 3 x 16 = 48
reduction               = (64 - 48) / 64 = 25%
```

The saving comes from the hole: an unallocated region the size of one outer entry's coverage needs no inner table at all. The count of 48 is the inner-table entries, as the notes count it; the 4-entry outer directory is not added.

### Quiz: Page table size

**Question**

On a 12-bit architecture with a single-level page table, how many entries does the page table need:

1. with 32-byte pages?
2. with 512-byte pages?

**Answer**

**32-byte pages: 128 entries. 512-byte pages: 8 entries.**

**Explanation**

The page size fixes the offset width, and the remaining address bits form the VPN. A single-level table has one entry per VPN.

```
32-byte pages:   offset = log2(32)  = 5 bits
                 VPN    = 12 - 5    = 7 bits
                 entries = 2^7      = 128

512-byte pages:  offset = log2(512) = 9 bits
                 VPN    = 12 - 9    = 3 bits
                 entries = 2^3      = 8
```

Equivalently, the 2^12 = 4096-byte address space divided into 32-byte pages gives 4096 / 32 = 128 pages, and into 512-byte pages gives 4096 / 512 = 8 pages. Larger pages mean fewer virtual pages and a smaller page table. The cost, covered elsewhere in the lecture, is internal fragmentation when a large page is not densely used.

### Quiz: LRU

**Question**

An array of 11 page-sized entries is accessed in a loop, one entry after another. The system has 10 pages (frames) of physical memory and uses the least recently used (LRU) replacement policy. What percentage of the accesses will lead to a page being demand paged (brought in from disk on a page fault)?

**Answer**

**100%. Every access faults.**

**Explanation**

LRU evicts the page that has gone longest without being used.

| Access | Frames hold (least recently used first) | Fault? | Evicted |
|---|---|---|---|
| 1 to 10 | 1 ... 10 | yes, each one (pages not yet loaded) | none |
| 11 | 2 ... 11 | yes | 1 |
| 1 | 3 ... 11, 1 | yes | 2 |
| 2 | 4 ... 11, 1, 2 | yes | 3 |
| 3 | 5 ... 11, 1, 2, 3 | yes | 4 |
| ... | ... | yes | always the page the loop needs next |

The first 10 pages load one at a time. Accessing page 11 evicts page 1, the least recently used, which is the very next page the loop needs. Bringing page 1 back evicts page 2, which is needed immediately after, and so on. The page LRU picks is always the one about to be used. LRU is only a heuristic, and this pathological pattern is why operating systems can be configured to use different replacement policies.

### Quiz: Checkpointing

**Question**

The more frequently you checkpoint:

- (a) the more state you will checkpoint
- (b) the higher the overheads of the checkpointing process
- (c) the faster you will be able to recover from a fault
- (d) all of the above

**Answer**

**(d) All of the above.**

**Explanation**

Checkpoint frequency is a tradeoff, and each of (a) to (c) is one side of it, which is why (d) is correct:

- (c) is true: with frequent checkpoints the most recent checkpoint is closer to the point of failure, so less execution has to be replayed and recovery is faster.
- (a) is true: when checkpoints are spaced out, many writes to the same page collapse into one dirtied page per checkpoint. Frequent checkpoints capture more of those individual writes, so more state is copied in total.
- (b) is true: copying more state more often costs more, so the overhead of checkpointing rises.

Faster recovery is bought with higher overhead and more checkpointed state.

## P3L3 Inter-Process Communication

### Quiz: IPC comparison

**Question**

Which will perform better for inter-process communication (IPC)?

- message-passing IPC
- shared memory IPC
- neither, it depends

**Answer**

**Neither, it depends.**

**Explanation**

Both approaches move data from one process's address space to another's, and each pays a different cost to do it.

- Message-passing IPC is not always better. Every `send` and every `recv` is a system call plus a data copy: on send the data is copied from the process into the kernel channel, and on receive from the channel into the receiving process. One request-response exchange therefore costs 4 user/kernel crossings and 4 data copies, and that cost recurs on every exchange and grows with the data size.
- Shared memory IPC is not always better. The kernel must first map the shared physical pages into each process's address space, and that mapping is costly. After setup the OS is out of the way, with no system calls per operation, though the application may still copy data into and out of the shared region.

Which is cheaper depends on how often the channel is used and how large the transfers are. A channel set up once and used many times amortizes the mapping cost. A single large transfer can also favor mapping, because copying a large payload through the kernel can take more CPU time than the map operation. For small, infrequent transfers the copy is cheaper. Windows uses this crossover in Local Procedure Calls (LPC): data below a size threshold is copied through a port-like channel, and larger data is potentially copied once into a page-aligned area that is then mapped into the target process.

### Quiz: Message queue system calls

**Question**

For message queues, which Linux system calls are used to:

1. send a message to a message queue
2. receive messages from a message queue
3. perform a message control operation
4. get a message identifier

**Answer**

**1. `msgsnd`, 2. `msgrcv`, 3. `msgctl`, 4. `msgget`.**

**Explanation**

These are the System V (SysV) message queue calls on Linux. They mirror the shape of the SysV shared memory application programming interface (API) (`shmget`, `shmat`, `shmdt`, `shmctl`): a `get` call creates or opens the construct and returns its identifier, and a `ctl` call sends control commands such as `IPC_RMID`, which removes it. A minimal exchange, with the key agreed through `ftok` as for a shared memory segment:

```c
struct msg { long mtype; char mtext[64]; } m = { .mtype = 1 };
key_t key = ftok("/some/agreed/path", 121);
int qid = msgget(key, IPC_CREAT | 0666);      // 4. get the queue identifier
strcpy(m.mtext, "ready");
msgsnd(qid, &m, sizeof(m.mtext), 0);          // 1. send
msgrcv(qid, &m, sizeof(m.mtext), 1, 0);       // 2. receive a type-1 message
msgctl(qid, IPC_RMID, NULL);                  // 3. control: destroy the queue
```

The Portable Operating System Interface (POSIX) also defines a message queue API (`mq_open`, `mq_send`, `mq_receive`, `mq_close`, `mq_unlink`), but the quiz asks for the Linux calls named in the lecture, which are the SysV ones.

## P3L4 Synchronization Constructs

### Quiz: Mutex Via Semaphore

**Question**

Complete the arguments in the initialization call `sem_init(&sem, ?, ?)` so that the semaphore behaves identically to a mutex used by threads within a single process.

**Answer**

**`sem_init(&sem, 0, 1)`**

**Explanation**

The POSIX semaphore call is `sem_init(&sem, pshared, count)`. The `pshared` flag says whether the semaphore is shared across processes, and `count` is the initial value.

- `pshared` is 0: the threads all belong to one process, so the semaphore is not shared across processes.
- `count` is 1: a semaphore initialized with 1 is a binary semaphore, which admits one thread at a time.

```c
sem_t sem;
sem_init(&sem, 0, 1);   // pshared = 0, count = 1
sem_wait(&sem);         // 1 -> 0: this thread enters; later arrivals wait
/* critical section */
sem_post(&sem);         // 0 -> 1: identical to unlocking the mutex
```

`sem_wait` decrements the counter from 1 to 0 and lets exactly one thread into the critical section; any thread arriving while the value is 0 waits. `sem_post` increments the counter back to 1, which is identical to the mutex being freed.

### Quiz: Spinlock Quiz 1

**Question**

Consider the following spinlock implementation. The lock is initialized as free (0); 1 indicates that the lock is busy.

```c
spinlock_init(lock):
	lock = free; // 0 = free, 1 = busy

spinlock_lock(lock):
	spin:
	if (lock == free) { lock = busy; }
	else { goto spin; }

spinlock_unlock(lock):
	lock = free;
```

Does this implementation correctly guarantee mutual exclusion? Is it efficient?

**Answer**

**Neither correct nor efficient.**

**Explanation**

- **Inefficient:** as long as the lock is not free, the `goto spin` cycle executes repeatedly and burns CPU cycles.
- **Incorrect:** with several threads or processes running concurrently, more than one of them can see at the same time that the lock is free and go on to execute `lock = busy`. Only one of them really sets the lock to busy; the other simply overwrites it and proceeds, believing it has acquired the lock. Both end up in the critical section. The check (`lock == free`) and the set (`lock = busy`) are separate steps, and threads can interleave between them.

### Quiz: Spinlock Quiz 2

**Question**

Here is a slightly different version of the same implementation, which avoids the `goto` statement.

```c
spinlock_lock(lock):
	while (lock == busy); // spin
	lock = busy;
```

Is this implementation correct (does it guarantee mutual exclusion), and is it efficient?

**Answer**

**Neither correct nor efficient.**

**Explanation**

- **Inefficient:** the `while` loop spins continuously on the CPU as long as the lock is busy.
- **Incorrect:** once the lock becomes free, several threads can see that it is free, exit the `while` loop, and all set the lock to busy. If they run concurrently, nothing purely in software guarantees that the check and the set are not interleaved, so there is a race condition.

Any purely software spinlock leads to the same conclusion: the check of the lock value and the set must happen as one atomic step, which needs a hardware atomic instruction such as `test_and_set`:

```c
spinlock_lock(lock) {
	while (test_and_set(lock) == busy);
}
```

### Quiz: Conflicting Metrics

**Question**

A spinlock has three performance goals:

1. reduce latency (the time to acquire a free lock);
2. reduce delay, or waiting time (the time to stop spinning and acquire a lock that has just been freed);
3. reduce contention (on the shared bus or interconnect, from the atomic memory references and the coherence traffic they cause).

Are there any conflicting goals? Check all that apply:

- 1 conflicts with 2
- 1 conflicts with 3
- 2 conflicts with 3

**Answer**

**1 conflicts with 3, and 2 conflicts with 3.**

**Explanation**

- **1 conflicts with 3 (checked):** reducing latency means executing the atomic operation as soon as possible, so the lock operation incurs an atomic immediately, which adds contention on the network.
- **2 conflicts with 3 (checked):** reducing delay means spinning on the lock continuously while it is held, so that the thread notices the release as soon as possible and tries to acquire it. That continuous access also creates contention.
- **1 conflicts with 2 (not checked):** whether reducing latency conflicts with reducing delay cannot be answered in the general case; it depends on the algorithm, so it is not marked as conflicting.

Both latency and delay improve by touching the lock sooner and more often, and every touch is traffic on the shared bus or interconnect.

### Quiz: Test and Test and Set Spinlock

**Question**

In a symmetric multiprocessor (SMP) system with N processors, what is the complexity of the memory contention, relative to the number of processors, that results from the test-and-test-and-set spinlock when the lock is freed? Give the answer for a cache-coherent system with write-update (WU) and for one with write-invalidate (WI).

For reference, the test-and-test-and-set (spin-on-read) lock spins on its cached copy and only executes the atomic once the cached value says free:

```c
spinlock_lock(lock) {
	while ((lock == busy) || (test_and_set(lock) == busy));
}
```

**Answer**

**Write-update: O(N). Write-invalidate: O(N^2).**

**Explanation**

Executing an atomic always triggers the coherence mechanism, whether or not the atomic changes the value. What differs is what that coherence traffic does to the other spinners.

- **WU, O(N):** the release updates every spinner's cached copy, so all N processors see at once that the lock is free and each issues one `test_and_set`. There are as many memory references as `test_and_set` operations, about N. The failed `test_and_set` operations also generate coherence traffic, but under WU it just updates the other caches with the value busy; a processor whose copy was busy before and is busy after keeps spinning on its cache without going to memory.
- **WI, O(N^2):** the release invalidates every processor's cached copy. Some processors re-read the lock from memory after another processor has already set it busy, and go back to spinning on the newly cached busy copy. Others re-read it before any `test_and_set` has executed, see it free, and issue a `test_and_set`. Only one of those succeeds, but every one of them, successful or not, invalidates everybody's cache again, including the caches of processors that had already seen the lock as busy. Up to N `test_and_set` operations, each forcing up to N cache refills from memory, gives on the order of N x N = N^2 memory references.

The root cause is that everyone sees the release at the same time and everyone tries to acquire the lock at the same time.

### Quiz: Queueing Lock Array

**Question**

Assume we are using Anderson's queueing spinlock, where each array element can have one of two values: `has_lock` (say 0) and `must_wait` (say 1). If a system has 32 CPUs, how large is the array data structure used in the queueing spinlock?

- 32 bits
- 32 bytes
- neither

**Answer**

**Neither.**

**Explanation**

- **32 bits** assumes one bit per element, since two values fit in one bit.
- **32 bytes** assumes one byte per element.

Both ignore the condition that makes the queueing lock's contention advantage work: each element of the array must sit on a different cache line. If two flags shared a cache line, writing one (to hand the lock to the next thread) would invalidate the whole line, and the processor spinning on the other flag would lose its cached copy. The size of the array therefore depends on the cache line size. With a 64-byte cache line:

```
32 elements x 64 bytes per cache line = 2048 bytes = 2KB
```

On an architecture with a different cache line size, the array is 32 times that line size.

## P3L5 I/O Management

### Quiz: I/O Devices

**Question**

For each device, mark whether it is typically used for input, output, or both:

- keyboard
- speaker
- display
- hard disk drive
- microphone
- network interface card (NIC)
- flash card

**Answer**

**Input: keyboard, microphone. Output: speaker, display. Both: hard disk drive, NIC, flash card.**

**Explanation**

- A keyboard and a microphone only capture data from the outside world and hand it to the CPU, so they are input devices.
- A speaker and a display only present data the CPU sends them, so they are output devices.
- A hard disk drive and a flash card are storage: the system writes data to them and later reads it back, so data moves in both directions.
- A NIC transmits packets onto the network and also receives packets from it, so it is used for both input and output.

### Quiz: I/O Devices as Files

**Question**

Three Linux commands write some content, either the contents of a file or the string "Hello, world", into the file `/dev/lp0`. What do these commands do?

**Answer**

**All three do the same thing: they print something to the lp0 printer device.**

**Explanation**

Commands of this kind, for illustration (the notes describe the commands but do not reproduce them):

```
cp file /dev/lp0
cat file > /dev/lp0
echo "Hello, world" > /dev/lp0
```

On UNIX-like systems every device appears as a special file under `/dev`. These files are handled by special filesystems (tmpfs and devfs) and are not stored on the real filesystem. Writing to such a file with the ordinary file interface sends the data to the device, and the device driver handles it in a device-specific way. `lp` stands for line printer, and `0` means the first line printer the system identified. Copying a file there, concatenating a file into it and echoing a string into it are all writes to the same device file, so each one sends its content to the printer.

### Quiz: Pseudo Devices

**Question**

Linux supports pseudo (virtual) devices, which do not represent actual hardware. Name the device that:

1. accepts and discards all output (produces no output);
2. produces a variable-length string of pseudo-random numbers.

**Answer**

**1. `/dev/null`. 2. `/dev/random`.**

**Explanation**

- `/dev/null` accepts anything written to it and throws it away, without producing anything. To discard the output of a process, redirect it to `/dev/null`.
- `/dev/random` produces a variable-length stream of pseudo-random numbers. The notes add that it has a more robust counterpart, `/dev/urandom`, and that one use of that device is to create files containing pseudo-random bytes. Neither device corresponds to a piece of hardware. The kernel implements both in software behind the same file interface as real devices.

### Quiz: Looking at /dev

**Question**

List the contents of the `/dev` directory in a Linux environment (for instance with `ls /dev`). Which device names do you see?

**Answer**

**Names such as `hda` or `sda`, `tty`, `null`, and `lp`.**

**Explanation**

- `hda` / `sda`: drives, such as hard drives, solid state disks (SSDs), or compact disc read-only memory (CD-ROM) drives.
- `tty`: special devices representing terminal stations, which can be used to pipe output to and from terminals.
- `null`: the null device from the pseudo devices quiz.
- `lp`: printers, as in `/dev/lp0` from the I/O devices as files quiz.

Each entry is a special file through which the OS exposes a device with the standard file interface. The notes give only the answer list, not the quiz's original options.

### Quiz: DMA vs. PIO

**Question**

For a hypothetical system, assume:

- a store instruction to a device register costs 1 cycle;
- configuring the direct memory access (DMA) controller costs 5 cycles;
- the bus is 8 bytes wide.

Which device access method is best for each device? Options: programmed I/O (PIO), DMA, or it depends.

1. keyboard
2. NIC

**Answer**

**Keyboard: PIO. NIC: it depends on the transfer size (PIO for small packets, DMA for large ones).**

**Explanation**

Both methods start with the same 1-cycle write to the device's command register, so that write cancels out. The comparison is the cost of moving the data. For a transfer of S bytes:

```
PIO data cost = ceil(S / 8) stores * 1 cycle  = ceil(S / 8) cycles
DMA data cost = 1 configuration     * 5 cycles = 5 cycles

PIO cheaper:  ceil(S / 8) < 5   ->  at most 4 stores  ->  S <= 32 bytes
equal cost:   ceil(S / 8) = 5   ->  33 <= S <= 40 bytes
DMA cheaper:  ceil(S / 8) > 5   ->  S > 40 bytes
```

| Device | Typical transfer | PIO cost | DMA cost | Better |
|---|---|---|---|---|
| Keyboard | one keystroke, a byte or two | 1 cycle | 5 cycles | PIO |
| NIC, small packet | 32 bytes | 4 cycles | 5 cycles | PIO |
| NIC, 1500-byte packet | 1500 bytes | ceil(1500 / 8) = 188 cycles | 5 cycles | DMA |

- Keyboard: a keystroke fits in one 8-byte store, so PIO costs one store (1 cycle). DMA always pays 5 cycles to configure the controller, which is more than the whole PIO transfer. DMA is therefore wrong here. "It depends" is also wrong, because no realistic keystroke is large enough to change the result.
- NIC: packet sizes vary. A packet small enough to need fewer than five stores (up to 32 bytes) is cheaper with PIO. Past 40 bytes DMA wins, because its cost stays at the single 5-cycle configuration step however large the transfer is, while PIO pays one more cycle for every 8 bytes. Neither method alone is right for every packet, so the answer is "it depends."

DMA also requires the data buffer to stay pinned (non-swappable) in physical memory until the transfer completes, because the DMA controller can only access physical memory.

### Quiz: inode Max File Size

**Question**

An inode has the following structure: 12 direct block pointers, plus one single indirect pointer, one double indirect pointer and one triple indirect pointer. Each block pointer is 4 bytes (4B).

1. If a block on disk is 1KB, what is the maximum file size this inode structure can support (to the nearest gigabyte (GB))?
2. What is the maximum file size if a block on disk is 8KB (to the nearest terabyte (TB))?

**Answer**

**1. 16GB. 2. 64TB.**

**Explanation**

A single indirect pointer points to a block full of pointers to data blocks. A double indirect pointer points to a block of single indirect pointers, and a triple indirect pointer points to a block of double indirect pointers. The number of pointers per block (PPB) is the block size divided by the pointer size, and:

```
addressable blocks = 12 + PPB + PPB^2 + PPB^3
max file size      = addressable blocks * block size
```

1KB blocks:

```
PPB                = 1024B / 4B = 256
addressable blocks = 12 + 256 + 256^2 + 256^3
                   = 12 + 256 + 65,536 + 16,777,216 = 16,843,020
max file size      = 16,843,020 * 1KB = 17,247,252,480 bytes  ~= 16GB
```

(GB and TB here are binary units: 1GB = 2^30 bytes, 1TB = 2^40 bytes.)

The triple indirect term dominates: 256^3 * 1KB = 2^24 * 2^10 bytes = 2^34 bytes = 16GB. The direct pointers add only 12KB, the single indirect pointer 256KB and the double indirect pointer 64 megabytes (MB).

8KB blocks:

```
PPB                = 8192B / 4B = 2048
addressable blocks = 12 + 2048 + 2048^2 + 2048^3
                   = 12 + 2,048 + 4,194,304 + 8,589,934,592 = 8,594,130,956
max file size      = 8,594,130,956 * 8KB = 70,403,120,791,552 bytes  ~= 64TB
```

Again the triple indirect term dominates: 2048^3 * 8KB = 2^33 * 2^13 bytes = 2^46 bytes = 64TB.

An eightfold increase in block size raises the limit about 4096-fold (16GB to 64TB). A larger block holds more pointers as well as more data, and that gain compounds through each indirect level. The cost of indirection is extra disk accesses. Without indirect pointers a data block takes at most two accesses (the inode, then the block). Through a double indirect pointer it takes four: the inode, two pointer blocks and the data block.

## P3L6 Virtualization

### Quiz: Virtualization Tech

**Question**

Based on the classical definition of virtualization by Popek and Goldberg, which of the following are virtualization technologies? Check all that apply.

- VirtualBox
- Java Virtual Machine (JVM)
- Virtual GameBoy

**Answer**

**VirtualBox only.**

**Explanation**

A virtual machine (VM) is an efficient, isolated duplicate of the real machine. The test is the word *duplicate*: the hardware the VM sees must be identical, or at least very similar, to the physical platform underneath.

- VirtualBox is system virtualization. The hardware visible to the VM matches the physical platform, so it qualifies.
- The JVM is a language runtime that gives Java applications system services and portability. Its interface is very different from the underlying physical machine, so it is not a duplicate.
- Virtual GameBoy is an emulator. It imitates GameBoy hardware, which differs from the hardware the emulator runs on, so it is not a duplicate either.

### Quiz: Virtualization Benefits (why it was not used everywhere)

**Question**

Virtualization has been around since the 1960s at IBM. Why was it not used ubiquitously from then on? Check all that apply.

- Virtualization was not efficient.
- Everyone used Microsoft Windows.
- Mainframes were not ubiquitous.
- Other hardware was cheap.

**Answer**

**Mainframes were not ubiquitous; other hardware was cheap.**

**Explanation**

Most companies ran commodity x86 servers rather than mainframes. It was simpler to buy another cheap machine per workload than to make several operating systems coexist on one. The notes state explicitly that the lapse was not because virtualization was inefficient and not because everyone used Windows.

### Quiz: Virtualization Benefits (why it came back)

**Question**

Why did virtualization become relevant again? Check all that apply.

- Servers were underutilized.
- Data centers were becoming too large.
- Companies had to hire more system administrators.
- Companies were paying high utility (power and cooling) bills.

**Answer**

**All four.**

**Explanation**

The one-machine-per-workload model held for decades until its costs piled up. Data centers grew too large, servers sat underutilized (average utilization around 10 to 20 percent), admin headcount rose, and power and cooling bills climbed. Companies ended up spending on the order of 70 percent of their information technology (IT) budget on operating expenses rather than on new hardware or software. Consolidating workloads onto fewer machines through virtualization cuts those operating costs.

### Quiz: Bare Metal or Hosted

**Question**

Classify each product as bare-metal (hypervisor-based, HV) or hosted (host OS based, OS):

- Kernel-based Virtual Machine (KVM)
- VMware Fusion
- VirtualBox
- VMware Player
- VMware ESX
- Citrix XenServer
- Microsoft Hyper-V

**Answer**

**HV: VMware ESX, Citrix XenServer, Microsoft Hyper-V. OS (hosted): KVM, Fusion, VirtualBox, VMware Player.**

**Explanation**

In the bare-metal (type 1) model, the virtual machine monitor (VMM), also called the hypervisor, manages the hardware directly. ESX, XenServer and Hyper-V are bare-metal. In Xen and XenServer a privileged service VM, domain 0 (dom0), runs all the device drivers. The notes list ESX under the same model but add that VMware has device vendors write drivers for the hypervisor itself, and that configuration, once done through a Linux-based control core, now goes through remote APIs. The notes do not describe Hyper-V's internals. In the hosted (type 2) model, a full host OS manages the hardware and integrates a VMM module. Fusion, VirtualBox and Player run on a host OS. KVM counts as hosted because it is a module inside Linux, and the Linux host manages the hardware. The notes add a caveat: in KVM the host OS switches into the module, which takes a hypervisor-like role, so the rest of Linux plays a secondary, supporting role, much like a privileged partition.

### Quiz: Problematic Instructions

**Question**

On earlier x86 architectures, the privileged CPU flags register was accessed with the POPF (pop flags) and PUSHF (push flags) instructions, which failed silently if not issued from ring 0, where the hypervisor resides. What can occur as a result?

- The guest VM could not request interrupts to be enabled.
- The guest VM could not request interrupts to be disabled.
- The guest VM could not find out the state of the interrupts enabled/disabled bit.
- All of the above.

**Answer**

**All of the above.**

**Explanation**

The guest OS runs in ring 1. Every one of these operations goes through POPF or PUSHF against the privileged register, and each one fails silently. A request to set the interrupt bit (enable or disable) never reaches the hypervisor, so the hypervisor cannot emulate it. Reading the bit fails too. Nothing traps and nothing reports an error, so the guest assumes each request completed. It may then treat some other data on the stack as if the register had supplied it. None of the first three operations works, so "all of the above" is the only correct option.

### Quiz: BT and PV

**Question**

Which of the following will cause a trap, exit the VM, and pass control to the hypervisor for both binary translation (BT) and paravirtualized (PV) VMs?

- Access to a page that has been swapped out.
- Update to a page table entry (PTE).

**Answer**

**Access to a swapped-out page only.**

**Explanation**

- Swapped-out page: the page is not present, so the hardware memory management unit (MMU) faults and passes control to the hypervisor. This happens regardless of the virtualization approach.
- PTE update: this traps only if the guest OS lacks write permission to the page tables it uses, which is a hypervisor design choice and not guaranteed for every BT or PV system, so the option is excluded. For example, with shadow page tables under full virtualization the hypervisor write-protects the guest's page tables, and under paravirtualization the guest registers its page tables and is denied write access (updates can then be batched into one hypercall).

### Quiz: Hardware Virtualization

**Question**

With hardware support for virtualization, guest VMs can now run unmodified and can have access to the underlying devices. Given this, is the split device driver model still relevant?

- Yes
- No

**Answer**

**Yes.**

**Explanation**

In the split device driver model, a front-end driver in the guest sends every device request to a back-end driver in the service VM. Consolidating all requests there lets the service VM make better decisions and enforce stronger policies about how the device is shared, such as fairness and priorities. It does this without depending on the physical device to support that sharing behavior itself.

## P4L1 Remote Procedure Calls

### Quiz: RPC failure (timeout)

**Question**

A remote procedure call (RPC) fails with a timeout. Which cause can the RPC runtime conclude?

- client packet lost
- server packet lost
- network link down
- server machine down
- server process failed
- server process overloaded
- all of the above
- any of the above

**Answer**

**Any of the above.**

**Explanation**

- Each of the six specific causes produces the same symptom on the client: no reply before the timer expires. A lost request, a lost reply, a downed link, a crashed machine, a crashed server process and an overloaded server process all look the same from the client side. The runtime cannot single out any one of them.
- "All of the above" is wrong as a conclusion. Every cause could in principle happen at the same time, so it is possible, but a timeout alone gives the runtime no evidence that all of them did.
- "Any of the above" is the only thing the runtime can conclude: one or more of these causes happened, and it cannot tell which.
- This is why RPC systems return a catch-all error for partial failures instead of a precise diagnosis. Working out the exact cause is too complex in principle and costs a lot of overhead. It would still be unlikely to give a definitive answer.

### Quiz: Return type of square_proc_1

**Question**

The SunRPC interface file `square.x` defines the procedure `SQUARE_PROC`, version 1, which takes a `square_in` and returns a `square_out`:

```
struct square_in  { int arg1; };
struct square_out { int res1; };

program SQUARE_PROG {
    version SQUARE_VERS {
        square_out SQUARE_PROC(square_in) = 1;
    } = 1;
} = 0x31230000;
```

What is the return type of the generated client wrapper `square_proc_1` when `square.x` is compiled with `rpcgen -C`, and when it is compiled with `rpcgen -C -M`?

**Answer**

**`square_out *` with `rpcgen -C`; `enum clnt_stat` with `rpcgen -C -M`.**

**Explanation**

- `rpcgen` is SunRPC's compiler. It turns the eXternal Data Representation (XDR) interface in the `.x` file into C stubs. `-C` asks for American National Standards Institute (ANSI) C output, and `-M` asks for multithreading-safe (thread-safe) code.
- With `rpcgen -C` the prototype is:

  ```c
  square_out *square_proc_1(square_in *, CLIENT *);
  ```

  The wrapper returns a pointer to the result, and the result lives in storage that the generated code allocates statically. Concurrent calls from several threads share that one result buffer, which is why the default output is not thread safe.
- With `rpcgen -C -M` the prototype is:

  ```c
  enum clnt_stat square_proc_1(square_in *, square_out *, CLIENT *);
  ```

  The caller passes a pointer to where the result should be written, so there is no shared static result. The return value is the status of the RPC call (for example `RPC_SUCCESS`).
- The thread-safe and non-thread-safe versions therefore have different prototypes and return different values. `CLIENT *` is the client handle that `clnt_create` returns at binding time, used on every call.
- `-M` only makes the generated code thread safe; it does not produce a multithreaded server. On Solaris, `-A` generates one. On Linux it must be written by hand.
- The lecture subtitles transcribe the second flag as `-N`. The quiz contrasts the thread-safe and non-thread-safe versions, which is `-M`. The lecture also writes the names as `squareproc_1` and `squareproc_1_svc`. `rpcgen` builds the names from the lowercased procedure name plus the version, so the generated names are `square_proc_1` and `square_proc_1_svc`.

### Quiz: XDR variable-length array, size in memory

**Question**

An XDR variable-length array of `int` has a maximum size of 5 (`int data<5>`) and is full, holding 5 elements. On a 32-bit machine, how many bytes does it take in the memory of the C process?

**Answer**

**28 bytes.**

**Explanation**

- `rpcgen` compiles a variable-length array into a struct with two fields: an integer `len` holding the actual number of elements, and a pointer `val` to where the elements are stored. The 5 in angle brackets is the maximum, not the actual length.
- Step by step on a 32-bit machine:
  - `len`: 4-byte integer, 4 bytes.
  - `val`: pointer, 4 bytes on a 32-bit machine.
  - The elements `val` points to: 5 integers x 4 bytes = 20 bytes.
  - Total: 4 + 4 + 20 = 28 bytes.

### Quiz: XDR variable-length array, size on the wire

**Question**

The same full variable-length `int` array of five elements (`int data<5>`) is sent from client to server. How many bytes does its XDR encoding take on the wire, not counting any RPC header or transport protocol bytes?

**Answer**

**24 bytes.**

**Explanation**

- XDR encodes a variable-length array as a 4-byte length followed by the elements. Every item is encoded in a multiple of 4 bytes, in big-endian byte order.
- Step by step:
  - Length (5): 4 bytes.
  - Five 4-byte integers: 5 x 4 = 20 bytes.
  - Padding: none, because every field is already a multiple of 4 bytes.
  - Total: 4 + 20 = 24 bytes.
- The in-memory size from the previous quiz is 28 bytes. The 4 extra bytes are the `val` pointer. The wire form carries the length and the data but not the pointer, because a pointer means nothing in the receiver's address space. The receiver reads the first 4 bytes to learn the length, allocates that much memory, and copies the rest of the stream into it.

## P4L2 Distributed File Systems

### Quiz: File Caching

**Question**

Where can files or file blocks be cached in a distributed file system (DFS) that has a single file server and many clients?

**Answer**

**In client memory, on the client's local storage, and in the server's memory.**

**Explanation**

| Location | Notes |
|---|---|
| Client memory | Part of the client's buffer cache, just as a regular file system caches blocks read from local disk. |
| Client local storage (hard disks, SSDs) | Retrieving portions of a file from local storage may be faster than going over the network to the remote file system. |
| Server memory | In the file server's buffer cache. |

The server buffer cache is the location whose benefit is least certain. Its usefulness depends on how many clients access the server at the same time and how their requests interleave. With high request interleaving there may be little locality across the combined stream of requests from many clients, so the server buffer cache may not help much.

### Quiz: DFS Data Structure

**Question**

Consider a DFS where file sharing is implemented via a server-driven mechanism and with session semantics. Which of the following should be part of the per-file data structures maintained by the server?

- readers
- current writer
- current writers
- version number

**Answer**

**Readers, current writers, and version number (not "current writer").**

**Explanation**

1. Server-driven means the server pushes invalidations to the clients, so it must know which clients have the file: the readers and the writers.
2. Under session semantics, changes become visible only when a session closes and a later client opens the file. Sessions can overlap, and each overlapping session can see and write a different version of the file, so there can be several concurrent writers. A single "current writer" field cannot represent that state; the server needs "current writers", so "current writer" is excluded and "current writers" is included.
3. A version number lets clients know which version they were given, and lets the server tell which clients have been modifying an old version of the file and which the newest one.

Session semantics does not specify what happens when all of these writers close the file: one version may become the valid one, the versions may be merged, or an error may be raised to the clients so they can resolve the conflict.

### Quiz: Replication vs. Partitioning

**Question**

Consider server machines that can hold 100 files each. Using three such machines, the DFS can be configured using replication or partitioning. How many total files can be stored in each configuration, and what percentage of the total files is lost if one machine fails?

**Answer**

**Replicated: 100 files, 0% lost. Partitioned: 300 files, 33% lost.**

**Explanation**

| | Replicated | Partitioned |
|---|---|---|
| Total files | 100 | 300 |
| Files lost if one machine fails | 0% | 33% |

```
Replicated:   every machine holds the same 100 files     -> total = 100
              one machine fails; 2 machines still hold all 100 -> lost = 0 / 100 = 0%
Partitioned:  each machine holds 100 different files     -> total = 3 x 100 = 300
              one machine fails; its 100 files are gone  -> lost = 100 / 300 = 33%
```

Partitioning gives greater scalability and replication gives greater fault tolerance, which is why a mixed approach (partition, then replicate each partition) offers more flexibility in achieving both size and resiliency.

### Quiz: NFS File Handle

**Question**

In the Network File System (NFS), a file handle can become stale. What does this mean?

- The file is outdated.
- The remote server is not responding.
- The file on the remote server has been removed.
- The file has been opened for too long.

**Answer**

**The file on the remote server has been removed.**

**Explanation**

On `open`, the NFS server creates a file handle, a byte sequence that encodes information about the server machine and the file. The client passes it with every later request. The handle becomes stale when the file is deleted or the server machine dies, and using it then produces an error.

- The file is outdated: no. Another client writing the file after the handle was issued may be a consistency problem, but it does not make the handle stale.
- The remote server is not responding: no. That is an RPC layer error, possibly just a network error; it has nothing to do with the file handle. A timeout says nothing about whether the handle still names a valid file; staleness means the file, or the server's knowledge of it, is gone.
- The file on the remote server has been removed: yes. The handle names a file that no longer exists.
- The file has been opened for too long: no. Some DFSs allow a client to keep a file open only for a limited time, but NFS is not one of them.

### Quiz: NFS Cache Consistency

**Question**

Which of the following file sharing semantics are supported by NFS in its cache consistency mechanisms?

- UNIX
- session
- periodic
- immutable
- neither

**Answer**

**Neither (by default).**

**Explanation**

- UNIX: no. As a distributed system, NFS does not guarantee that an update to a file is immediately visible to other clients.
- Session: not purely. NFS flushes changes on `close` and checks with the server on `open`, but it can be configured to check periodically for intermediate updates during a session (by default every 3 s for files, 30 s for directories). Those checks break session semantics when several clients update a file concurrently.
- Periodic: not purely. Changes still propagate on `close` and are checked on `open`, as in session semantics.
- Immutable: no. NFS allows files to be modified.

NFS has session-like and periodic-like elements, and which one it resembles depends on configuration. If the periodic checks are disabled, NFS behaves with session semantics.

## P4L3 Distributed Shared Memory

This lecture has three sets of quizzes: the implementing distributed shared memory (DSM) quiz, the DSM performance quiz, and five consistency-model quizzes. The consistency-model timelines appear only in the video frames, and the lecture notes describe them only as far as the narration does. The timelines below are minimal reconstructions that match what the narration describes. Quizzes 1, 3, 4 and 5 follow the worked examples in the Final Exam Supplementary Questions document, with P3's second read in quiz 3 changed to match the notes. Quiz 2 follows the "Sequential, not allowed" timeline in the Final Exam Review Questions document. None of them is a copy of the video frames.

Notation: `W(m1)x` means "write value x to memory location m1" and `R(m1)x` means "read value x from m1". The lecture writes these as W_m1(x) and R_m1(x). All memory starts at 0, and time runs left to right.

### Quiz: Implementing DSM

**Question**

According to the paper *Distributed Shared Memory: Concepts and Systems* (Protic et al.), what is a common task that is implemented in software in hybrid (hardware plus software) DSM implementations?

- prefetch pages
- address translation
- triggering invalidations

**Answer**

**Prefetch pages.**

**Explanation**

- **Prefetch pages: correct.** Every hybrid system described in the paper's hybrid DSM section lists prefetching as one of its software tasks. Whether prefetching helps depends on the application and its access pattern, which makes it a good fit for a flexible software implementation.
- **Address translation: wrong.** It is concretely defined, so it is easier to implement with hardware support.
- **Triggering invalidations: wrong.** It is also concretely defined, so it is also easier to implement in hardware.

The paper gives an example: hybrid systems such as Plus handle data replication and migration in software and do coherence management in hardware.

### Quiz: DSM Performance

**Question**

If access latency as a performance metric is a primary concern, which of the following techniques would be best suited in your DSM design? Check all that apply.

- migration
- caching
- replication

**Answer**

**Caching and replication, not migration.**

**Explanation**

The right answer depends on the access algorithm, which is the pattern of reads and writes the applications perform. There are three patterns: single reader/single writer (SRSW), multiple readers/single writer (MRSW), and multiple readers/multiple writers (MRMW). The lesson designs for the general MRMW case.

- **Migration: wrong.** Migration moves the only copy of the state to whichever node accesses it. That works for SRSW, where only one node uses the state at a time. With multiple readers and writers, the page would flip back and forth between competing nodes, so migration can raise access latency in the general case.
- **Caching: correct.** Caching brings the data to the node that accesses it, which lowers the latency of later operations on that data.
- **Replication: correct.** Replication creates copies of the data that may sit closer to where it is accessed, which also lowers latency.

Caveat: with multiple concurrent writes, caching and replication have their own cost, because every copy has to be kept consistent. The Sprite file system disabled caching of a file whenever it detected multiple concurrent writers, to avoid repeated invalidations or loss of consistency. A DSM home node can likewise turn caching of a page on or off as conditions change.

### Quiz: Consistency Models Quiz 1

**Question**

Two processes, P1 and P2. Is this execution sequentially consistent?

Reconstructed timeline (P1 makes all the updates):

```
time ->   t1        t2        t3        t4        t5
P1:       W(m1)x              W(m3)y
P2:                 R(m1)0              R(m1)x    R(m3)y
```

**Answer**

**Yes, it is sequentially consistent.**

**Explanation**

Sequential consistency has two requirements. All processes must see the same interleaving of operations, and each process's operations must appear in the order that process issued them. Updates do not have to be visible immediately.

1. All updates come from P1: first m1 = x, then m3 = y.
2. P2 sees m3 = y only after it has already seen m1 = x, so P2 sees P1's writes in the order P1 issued them.
3. One legal single ordering exists: P2's R(m1)0, then W(m1)x, then W(m3)y, then P2's R(m1)x, then P2's R(m3)y. Every read returns the value that this ordering gives it.

The execution would violate sequential consistency if P2 had read y at m3 while its reads of m1 still returned 0, because P2 would then be seeing P1's writes out of order.

### Quiz: Consistency Models Quiz 2

**Question**

Processes P1 through P4. Is this execution sequentially consistent? Is it causally consistent?

Reconstructed timeline (P1 and P2 write different locations without reading anything first, and P3 and P4 see the two updates in opposite orders):

```
time ->   t1        t2        t3        t4
P1:       W(m1)x
P2:       W(m2)y
P3:                 R(m1)x    R(m2)0
P4:                 R(m2)y    R(m1)0
```

**Answer**

**Not sequentially consistent, but causally consistent.**

**Explanation**

1. **Sequential: no.** P3 sees m1 = x while m2 is still 0, so for P3 the m1 write came first. P4 sees m2 = y while m1 is still 0, so for P4 the m2 write came first. Sequential consistency requires every process to see the same interleaving, and this disagreement rules it out.
2. **Causal: yes.** Causal consistency only orders writes that may be causally related, which means a process read one value before writing another. P2 wrote m2 without reading m1, so the two writes are concurrent, and different processes may see concurrent writes in different orders. Each writer issued only one write, so the rule about one processor's writes staying in order does not come into play.

On a causally consistent memory this behavior is legal. On a system that claims to be sequentially consistent, it would mean the implementation is wrong.

### Quiz: Consistency Models Quiz 3

**Question**

A very similar set of executions, with a different focus on P3 and P4. Is it sequentially consistent? Is it causally consistent?

Reconstructed timeline (P2 writes y to m2, P1 reads m2 and sees y and then writes z to m3, and P3 and P4 see the m2 and m3 updates in opposite orders):

```
time ->   t1        t2        t3        t4        t5
P1:                 R(m2)y    W(m3)z
P2:       W(m2)y
P3:                                     R(m2)y    R(m3)0
P4:                                     R(m3)z    R(m2)0
```

**Answer**

**No to both: neither sequentially nor causally consistent.**

**Explanation**

1. **Sequential: no.** P3 sees y at m2 while m3 is still 0, so for P3 the m2 write came first. P4 sees z at m3 while m2 is still 0, so for P4 the m3 write came before P2's write of y. The two processes disagree on the order, which sequential consistency forbids. The constraints form a cycle:

   ```
   W(m2)y      <  P1 R(m2)y    (P1 read y, so the write came first)
   P1 R(m2)y   <  W(m3)z       (P1's program order)
   W(m3)z      <  P4 R(m3)z    (P4 read z)
   P4 R(m3)z   <  P4 R(m2)0    (P4's program order)
   P4 R(m2)0   <  W(m2)y       (P4 read 0, so the write came after)
   ```

   The chain returns to W(m2)y, so no single ordering can exist.

2. **Causal: no.** Before writing z to m3, P1 read m2 and saw y. The value z may have been computed from y, so the two writes may be causally related, and every process must see the m2 update before the m3 update. P4 sees z at m3 and then still reads 0 at m2, which reverses that order.

The only difference from quiz 2 is P1's read of m2 before its write to m3. Without that read the writes would be concurrent, and seeing them in opposite orders would be causally consistent.

### Quiz: Consistency Models Quiz 4

**Question**

A weak consistency execution, in which the processes perform synchronization (sync) operations in addition to reads and writes. Is this execution weakly consistent?

Reconstructed timeline (P1 writes and then syncs, while P2 and P3 only read and never sync):

```
time ->   t1        t2        t3        t4        t5
P1:       W(m1)x    W(m2)y    sync
P2:                                     R(m2)y    R(m1)0
P3:                                     R(m1)x    R(m2)0
```

**Answer**

**Yes, it is weakly consistent.**

**Explanation**

Weak consistency only guarantees visibility at synchronization points, and both sides have to sync. The writer syncs to push its updates out, and the reader syncs to pull in other processes' updates. P1's sync makes its updates available, but P2 and P3 never sync. The DSM therefore promises nothing about what they see, and any order of observed values is allowed. Weak consistency makes no ordering guarantees unless the program uses explicit sync operations.

### Quiz: Consistency Models Quiz 5

**Question**

Ignoring the sync operations in quiz 4, is the rest of the execution causally consistent?

Timeline (quiz 4 without the sync):

```
time ->   t1        t2        t3        t4        t5
P1:       W(m1)x    W(m2)y
P2:                                     R(m2)y    R(m1)0
P3:                                     R(m1)x    R(m2)0
```

**Answer**

**No.**

**Explanation**

Causal consistency requires every other processor to see one processor's writes in the order they were issued. It does not allow them to be reordered.

1. P1 wrote m1 = x before m2 = y.
2. P2 sees y at m2 and then 0 at m1, so P2 sees P1's second write without its first. P1's writes appear out of order.

Quizzes 4 and 5 together show the trade-off between the two models. When the readers never sync, the execution is weakly consistent by default, because weak consistency promises a reader nothing until it syncs. The same reads break causal consistency, which keeps each processor's writes in order without needing any sync.

## P4L4 Datacenter Technologies

### Quiz: Datacenter

**Question**

How many datacenters are there worldwide in 2015, and how much space, in square feet, is required to house them? (The lecture poses these questions "just for fun".)

**Answer**

**About 510,000 datacenters, occupying about 285.5 million square feet (2011 figures).**

**Explanation**

The lecture answers with 2011 numbers because definitive data exists for that year. The figures were aggregated by datacenterknowledge.com. Current estimates are much higher, and the numbers keep changing all the time. The point is the scale: hundreds of thousands of facilities and hundreds of millions of square feet.

### Quiz: Homogeneous Design

**Question**

Consider a toy shop where every worker knows how to build any type of toy (a homogeneous architecture). If the rate at which new orders arrive starts increasing, how do you keep this architecture balanced?

**Answer**

**Add more of everything: more workers, more work benches, and more tools and parts.**

**Explanation**

The toy shop maps onto an internet service as follows:

| Toy shop | Internet service |
|---|---|
| Workers | Processes |
| Work benches | Servers (nodes) |
| Tools and parts | Storage, the state needed to execute the service |

Every node can process any request type and perform any step of the request processing. No decision is needed about what the new workers will do or which specific tools or parts to add, so a little more of everything keeps the shop balanced. Management stays simple: adding resources still takes time, but little thought goes into configuring them. The same property lets the front-end load balancer stay simple, for example by assigning requests round-robin to the next available node.

### Quiz: Heterogeneous Design

**Question**

Consider a toy shop where every worker knows how to build some specific toy (a heterogeneous architecture). If the rate of incoming toy orders increases, how do you keep this architecture balanced?

**Answer**

**Profile the incoming orders first, then add the specific workers, work benches and parts the profile calls for.**

**Explanation**

In the end you again add workers, work benches and parts (processes, server nodes, storage). Before you can, you must profile two things:

1. What kinds of toys (request types) the external users are ordering.
2. What resources each of those request types requires.

Only after this profiling can you tell which resources to add to keep the design balanced. Adding capacity without profiling may add the wrong kind of node. A node specialized for one request type cannot take excess requests of another type, even when it is otherwise idle, so the wrong additions leave hotspots with long backlogs. Managing a heterogeneous design is therefore much more complex than managing a homogeneous one.

### Quiz: Scale Out Limitations

**Question**

In the homogeneous toy shop, the manager keeps scaling up as order rates increase, adding workers, work benches and parts. Until when does this work? (Hint: is endless scaling possible?)

**Answer**

**Not forever. It stops when the manager can no longer control more resources, or when the shop is physically full.**

**Explanation**

Two limits appear in the toy shop:

- **Management capacity.** A single manager has a limited amount of attention, so at some point they cannot control any more resources.
- **Physical space.** Only so many staff fit in the shop.

Outsourcing could help, but that option is closed if the manager trusts only their own workers.

Internet services hit the same limits. The size of the datacenter bounds how many resources can be placed there, and the complexity of the management processes bounds how many different things can be managed. Running your own software stacks, operating systems and services tightens both constraints. Cloud computing emerged to address these limits on scale.

### Quiz: Cloud Computing Definitions

**Question**

An excerpt from the National Institute of Standards and Technology (NIST) definition of cloud computing, published October 25, 2011:

> Cloud computing is a model for enabling ubiquitous, convenient, on-demand network access to a shared pool of configurable computing resources (e.g., networks, servers, storage, applications, and services) that can be rapidly provisioned and released with minimal management effort or service provider interaction.

Map the phrases "ubiquitous", "on-demand", "shared pool", "rapidly provisioned" and "minimal management effort" onto the four cloud computing requirements:

- elastic resources
- fine-grained pricing
- professionally managed
- API based access

**Answer**

| Requirement | Phrases |
|---|---|
| Elastic resources | **on-demand, shared pool, rapidly provisioned** |
| Fine-grained pricing | **none (left blank)** |
| Professionally managed | **minimal management effort** |
| API-based access | **ubiquitous** |

**Explanation**

- **Elastic resources:** capacity should track demand. "On-demand" and "rapidly provisioned" (and released) describe resources that grow and shrink with need. A "shared pool" is what makes that possible: by the law of large numbers, many clients' peaks are shifted in time, so a fixed pool can absorb them.
- **Fine-grained pricing:** nothing in the definition talks about pricing, so this row stays empty. This is the trap in the quiz.
- **Professionally managed:** "minimal management effort or service provider interaction" means the provider, not the customer, does the managing.
- **API-based access:** "ubiquitous" network access means the resources can be reached and configured from anywhere, at any time, through APIs (web-based, library-based or command line-based).

The lecture adds that there is no solid, well-established definition of cloud computing that the whole community subscribes to. The NIST definition is one adopted definition.

