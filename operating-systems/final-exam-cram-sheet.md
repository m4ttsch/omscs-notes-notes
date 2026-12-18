---
id: operating-systems-final-exam-cram-sheet
title: Final Exam Cram Sheet
course: operating-systems
lecture: final-exam-cram-sheet
---

# Final Exam Cram Sheet

Formulas, worked numbers and traps for the final exam, covering lectures P3L1 to P4L4.

## Units and powers of 2

| n | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2^n | 2 | 4 | 8 | 16 | 32 | 64 | 128 | 256 | 512 | 1024 |

```
2^10 = 1 K, 2^20 = 1 M, 2^30 = 1 G, 2^40 = 1 T, 2^50 = 1 P
Split the exponent: 2^23 = 2^3 x 2^20 = 8 M; 2^39 = 2^9 x 2^30 = 512 G
B = byte, b = bit, 1 B = 8 b. 32-bit pointer or int = 4 B. Multiply powers of 2 = add exponents.
```

## P3L1 Scheduling

### Basics

- **Central processing unit (CPU) scheduler** picks a task from the **ready queue (runqueue)**. Runs when the CPU goes idle, a new task becomes ready, or a **timeslice expires**.
- **Run-to-completion:** FCFS (first come first serve); SJF (shortest job first; runtime estimated from history: last run or windowed average).
- **Preemptive:** SJF + preempt, priority scheduling, round robin (RR) with timeslices.
- **Starvation:** a low-priority task never runs. Fix: **priority aging** (effective priority = f(priority, time spent in the runqueue)).
- **Priority inversion:** T3 (low) holds a mutex, T2 (mid) preempts T3, T1 (high) blocks on the mutex. Runs T2, T3, T1 instead of T1, T2, T3. Fix: **boost the mutex owner** to the waiter's priority until it releases, then drop it back. This is why a mutex records its owner.

### Metrics

Here I/O means input/output.

```
Throughput = jobs completed / total time
Avg completion = sum(finish - arrival) / n
Avg wait = sum(first start - arrival) / n
  (arrival = 0 when all tasks start together)
CPU util = useful CPU time / total elapsed time
  (total = useful + switch time when the CPU never idles)
I/O util = time with ≥1 I/O in progress / cycle time
  Shortcut (I/Os back to back in the cycle): busy = first I/O issued → last I/O done,
  overlaps counted once. Valid only if the device idles before the next cycle's
  first I/O; else ~100%.
```

```
Preemptive priority quiz (P3 < P2 < P1): T3 arrives 0, needs 4 s; T2 arrives 3, needs 4 s;
T1 arrives 5, needs 3 s. Finish T1 = 8, T2 = 10, T3 = 11.
Avg completion = (3 + 7 + 11) / 3 = 7 s (not 29/3).
```

### Timeslice problems (method)

- Draw **one repeating cycle**. An I/O-bound task runs until it issues I/O **or** its slice ends, whichever comes first. The CPU-bound task runs the **full slice**. Add one context switch per task turn.
- Check each I/O finishes before that task's next turn, so the cycle truly repeats.

```
Lecture + practice final: 10 I/O tasks (1 ms CPU, then 10 ms I/O; the device serves all
I/Os in parallel), 1 CPU task, 0.1 ms switch.
Slice 1 ms: CPU 11 / 12.1 = 91%; I/O ~100% (next round's first I/O at 13.1 starts before
  the last one ends at 20.9).
Slice 10 ms: CPU 20 / 21.1 = 95%; I/O 19.9 / 21.1 = 94%.
Slice 20 ms: cycle = 10(1 + 0.1) + (20 + 0.1) = 31.1. CPU = 30 / 31.1 = 96%.
  I/O busy 1.0 to 10.9 + 10 = 20.9, i.e. 19.9 ms; I/O = 19.9 / 31.1 = 64%.
```

| Timeslice | Short | Long |
| --- | --- | --- |
| Good for | I/O-bound / interactive (responsive, issues I/O sooner) | CPU-bound (fewer switches, better throughput) |
| Cost | More context-switch overhead | Worse response time |

> **Trap:** timeslice should be much larger than context switch time.

Multi-level feedback queue (MLFQ), the Linux O(1) scheduler, and the Completely Fair Scheduler (CFS).

### MLFQ vs O(1) vs CFS

| | MLFQ | O(1) (Linux 2.5) | CFS (2.6.23+) |
| --- | --- | --- | --- |
| Structure | Queues per priority | Active + expired arrays, 140 queues + bitmap | Red-black tree by **vruntime** |
| Picks | Head of highest nonempty queue | First set bit, head of queue | Leftmost = smallest vruntime |
| Timeslice | **Shortest at top** | **Longer for higher priority** | No fixed slice |
| Feedback | Used whole slice: down. Yielded early: stays/up | **Sleep time**: interactive -5, CPU-bound +5 | vruntime grows faster for low priority |
| Cost | - | O(1) select + add | O(1) select, O(log n) add |
| Weakness | - | Interactive jitter, unfair | - |

- O(1) priorities: 0-99 real-time, 100-139 timesharing, default 120, nice -20..19. **Lower number = higher priority**. Slice used up: move to expired. Active empty: swap arrays.

### Multi-CPU and hyperthreading

- **Cache affinity:** keep a task on the same CPU (warm cache). Per-CPU runqueues + load balancer (queue length; idle CPU pulls work). **Non-uniform memory access (NUMA) aware:** keep a task near its memory node.
- **Hyperthreading / simultaneous multithreading (SMT):** several register sets (hardware contexts) on one core; only one thread executes at a time, but switching takes only a few cycles. Hides memory latency (dynamic random-access memory (DRAM) = hundreds of cycles). Switch if idle time > 2 x context switch time.
- **Fedorova paper:** co-schedule a mix of CPU-bound and memory-bound threads on SMT cores. Metric: **cycles per instruction (CPI)** (CPU-bound low CPI, memory-bound high CPI). Mixed CPI = best pipeline use. Caveat: real apps' CPIs are not that distinct.
- **Hardware counters** (cache misses, instructions per cycle (IPC), power) guess workload type.

```
IPC = instructions per cycle (higher better); CPI = cycles per instruction (lower better);
IPC = 1 / CPI.
Multicore: max IPC counts ALL cores in parallel. Shared bus: memory ops from different cores
wait in line.
```

## P3L2 Memory Management

### Page tables

- Virtual address = **virtual page number (VPN) | offset**. Page table maps VPN → **physical frame number (PFN)**; PFN + offset = physical address. Offset unchanged (pages and frames same size).
- One page table per process; control register `CR3` points to it (context switch reloads it). Faulting address goes in `CR2`.
- Page table entry (PTE) bits: **present/valid**, **dirty** (written, must write back), **accessed** (used for least recently used (LRU)), protection R/W (read/write), U/S (user/supervisor).
- **Allocation on first touch.** Page fault: not present (swap in), protection violation, or unallocated address (SIGSEGV); error code + CR2 tell them apart.

```
offset bits = log2(page size): 4 KB → 12, 2 MB → 21, 1 GB → 30
VPN bits = address bits - offset bits; # entries = 2^(VPN bits)
table size = # entries x entry size
32-bit, 4 KB, 4 B PTE: 2^20 x 4 B = 4 MB per process
32-bit, 2 MB pages: 32 - 21 = 11 → 2^11 entries
64-bit, 4 KB, 8 B PTE: 2^52 x 8 B = 2^55 = 32 PB
2-level: one inner table covers 2^(inner bits + offset bits) bytes;
  inner entries = (# used chunks) x 2^(inner bits)
```

### Page-table quizzes

- Lecture 2-level quiz: 12-bit address, 2|4|6 split, first 2 KB + last 1 KB used. Chunks of 1 KB, 3 used → 3 x 16 = **48** entries vs 64 flat.
- 12-bit, 32 B pages → 2^7 = 128 entries. 512 B pages → 2^3 = 8 entries.
- **More levels:** smaller table, but more memory accesses per translation. 4-level translation lookaside buffer (TLB) miss = 4 PTE reads + 1 data = **5**.
- **Double page size → table halves.** 4 KB → 2 MB shrinks the table 512x.

| Bigger pages | Smaller pages |
| --- | --- |
| Smaller table, more TLB reach. Cost: **internal fragmentation**. Good for big in-memory databases (DBs) | Less waste, bigger table. Linux default 4 KB |

### TLB, inverted tables, segmentation

- **TLB:** memory management unit (MMU) cache of translations, includes protection bits. High hit rate due to temporal + spatial locality.
- **Inverted page table:** one entry per **physical frame**, system-wide. Search key (process ID (PID), VPN); **index of the match = frame number**. Size scales with random-access memory (RAM). Linear search is slow; fix = TLB + **hashed page table**.
- **Segmentation:** variable-size logical segments (code, heap, stack). Selector + offset → descriptor table base + offset = **linear address** → then paging. Pure: base + limit. x86-64 defaults to paging only.

### Allocators

| | External frag | Internal frag |
| --- | --- | --- |
| Meaning | Enough free memory in total, but not contiguous | Wasted space inside an allocated block |

- External-frag example: 16 frames, requests of 2 or 4 contiguous frames. Placing 4-frame requests on 4-frame boundaries lets freed frames coalesce. An allocator must be able to **coalesce** free frames.
- **Buddy:** power-of-2 blocks, split in halves, on free merge with the same-size buddy, recursively up (buddy addresses differ in one bit). 5 pages → 8. Weakness: internal frag.
- **Slab:** per-object-type caches of exact size, built on contiguous slabs (`task_struct` ~1.7 KB). No internal frag; freed slot always fits the next object. Linux: buddy for pages, slab for objects.

### Demand paging and replacement

- Fault → trap → operating system (OS) finds page in swap, I/O → free frame → update PTE → **restart the same instruction**. Page may land in a different frame. **Pinned** pages stay resident (direct memory access (DMA)).
- Page-out daemon runs when used memory passes a threshold and CPU use is low. Prefer **clean** pages. Linux: LRU with **second chance**.
- LRU quiz: 11 pages in a loop, 10 frames → **100%** misses.

### Copy-on-write and checkpointing

- **Copy-on-write (COW):** on fork, the child maps the same physical pages, **write-protected**. A write faults → OS copies only that page. Read-only pages are never copied.
- **Checkpointing:** write-protect, copy while running, then copy only **dirty pages** (incremental). Cost: recovery rebuilds from the diffs. Uses: **rewind-replay** debugging, **migration** (repeat rounds, then a brief pause).
- More frequent checkpoints: faster recovery, more overhead, more state copied (quiz answer: all of the above).

## P3L3 IPC

Inter-process communication (IPC).

SysV is System V; POSIX is the Portable Operating System Interface; shm is shared memory.

| | Message passing | Shared memory |
| --- | --- | --- |
| Examples | Pipes (byte stream, 2 ends), message queues (messages, priorities), sockets | SysV, POSIX shm, mmap'd files |
| Kernel role | Every send/recv is a syscall + copy | Only at setup; then out of the way |
| Benefit | Simple, kernel handles sync | No per-message crossings |
| Cost | Request + response = **4 crossings, 4 copies** | Mapping cost; you write sync + protocol |

- **Copy vs map:** mapping is expensive up front, pays off when reused or data is large. Windows local procedure call (LPC): small = copy, large = map.
- A shared region need not have the same virtual address in each process, or be physically contiguous.

| | System V | POSIX |
| --- | --- | --- |
| Object | Segment, persists until removed or reboot | File in **tmpfs** (/dev/shm) |
| Create/open | ftok → shmget | shm_open |
| Attach/detach | shmat / shmdt | mmap / munmap |
| Destroy | shmctl(IPC_RMID) | shm_unlink |

- Sync: pthread mutex/condvar with `PTHREAD_PROCESS_SHARED`, **allocated inside the shared region**. Or message queues / semaphores.
- SysV msg queue calls: `msgsnd msgrcv msgctl msgget`.
- Design: one big segment needs an in-region memory manager; many small = preallocated pool, free segment ids passed via a msg queue. Data larger than a segment: transfer in rounds with progress flags in the shared struct.

## P3L4 Synchronization Constructs

- Why beyond mutex/CV (condition variable): error-prone, lack expressive power (need helper variables), all need **hardware atomics**.
- **Spinlock:** the waiter spins on the CPU (a mutex waiter blocks). Spins until free or preempted.

> **Trap:** Spin or block? Spin only on a multiprocessor when the owner is running on another CPU and the critical section is short (expected wait < ~2 context switches). Otherwise block. Uniprocessor: always block. An **adaptive mutex** chooses (it records the owner).

- **Semaphore:** counter. wait: >0 decrement + go, 0 block. post: increment. Init N admits N threads at once; init 1 = mutex (binary). `sem_init(&s, pshared, count)`; mutex for threads = `(&s, 0, 1)`. P = wait, V = post.
- **RW lock** (read-write lock): many readers or one writer. Implementations differ on recursive unlock, upgrade, priority.
- **Monitor:** lock/unlock/signal automatic on entry/exit (Mesa, Java `synchronized`; only notify is explicit).
- Serializers (priority), path expressions (regex), **barrier** (block until n arrive, reverse of semaphore), rendezvous, **read-copy-update (RCU)** (optimistic, wait-free).

### Atomics and caches

- Software-only spinlocks (both quizzes): **incorrect AND inefficient**. Check + set must be atomic.
- `test_and_set`: returns the old value, sets 1. Got 0 = you hold it. Others: `read_and_increment`, `compare_and_swap`.
- Bus: one memory ref in flight. Interconnect: multiple (to different modules).
- Atomics **bypass the cache** (lecture model) and **always** generate coherence traffic, even if the value is unchanged.

| Write policy | On a CPU write |
| --- | --- |
| No write to cache | Go to memory, invalidate the cached copy |
| **Write-through** | Update cache AND memory now |
| **Write-back** | Update cache only (dirty); memory later (eviction) |

| Coherence | Other copies | + | - |
| --- | --- | --- | --- |
| **Write-invalidate** | Invalidated, next read misses | Less bandwidth, amortized | Misses later |
| **Write-update** | Updated, next read hits | Data ready | Traffic every write |

> **Trap:** Hardware decides the protocol, not the programmer. NCC (non-cache-coherent) = software fixes stale copies.

### Spinlock metrics and variants

- **Latency** = time to get a FREE lock. **Delay** = release → waiter acquires. **Contention** = bus traffic (also slows the owner).
- Conflicts: latency vs contention, delay vs contention.

T&S is test-and-set; WU is write-update; WI is write-invalidate.

| Lock | Latency | Delay | Contention |
| --- | --- | --- | --- |
| test-and-set | best | good | terrible (every spin to memory) |
| Test-and-test-and-set (spin on read) | ok | ok | NCC: same as T&S; WU: O(N); **WI: O(N^2)** |
| Delay after release | ok | worse | better |
| Delay every reference | ok | worst | better, works on NCC |
| Queueing (Anderson) | **bad** | **great** | **best** |

- Test-and-test-and-set (TTAS): `while(lock==busy || test_and_set(lock)==busy)`, short-circuit spins in cache. Problem: everyone sees the release at once and all try at once.
- **Static delay** (CPU ID x critical section length): wastes time at low load. **Dynamic** (random, range by failed test-and-set count, backoff): watch long critical sections.
- **Queueing lock:** array of N flags (has-lock/must-wait), ticket via **`read_and_increment`** on queuelast, spin on own flag. Needs cache coherence + **each flag in its own cache line**. Size = N x line (32 CPUs x 64 B line = 2 KB).
- Anderson results (Sequent, 20 CPUs, WI): **high load** queueing best, spin on read worst, static > dynamic, every-ref > on-release. **Light load** spin on read good, dynamic > static, queueing worst. No single best.

## P3L5 I/O Management

- Device = **command, data, status registers** + internal logic (microcontroller, memory). Controller attaches to an interconnect (Peripheral Component Interconnect Express (PCIe)). Drivers give **device independence** and **diversity**.

| Type | Data | Example |
| --- | --- | --- |
| Block | Fixed blocks, any block directly | Disk |
| Character | Serial chars, get/put | Keyboard |
| Network | Variable-size chunks | Network interface card (NIC) |

- CPU → device: **memory-mapped I/O** (base address registers (BARs)) or **I/O ports** (in/out). Device → CPU: **interrupts** (fast; overhead, cache pollution) or **polling** (when convenient; delay or CPU waste).

### PIO vs DMA

| | PIO (programmed I/O) | DMA |
| --- | --- | --- |
| Who moves data | CPU, store by store | DMA controller |
| Steps | Write command reg, copy data into data regs, repeat until done | Write command, configure DMA (address + size) |
| Best for | Small transfers (keyboard) | Large transfers |
| Catch | CPU busy | Setup cost, buffer **pinned** |

```
PIO accesses = 1 + ceil(bytes / register width)
1500 B packet, 8 B regs: 1 + 188 = 189
Quiz (store 1 cycle, DMA setup 5, 8 B bus):
Cmd store is common to both and cancels: ceil(B/8) data stores vs 5 setup
→ PIO ≤ 32 B (≤ 4 stores), tie 33-40 B, DMA > 40 B
```

- Path: syscall → in-kernel stack (e.g. Transmission Control Protocol/Internet Protocol (TCP/IP), file system (FS)) → driver → device; results come back in reverse.
- **OS bypass:** device registers mapped into the process, user-level driver (library). Device needs enough registers (some kept by the OS) + must **demultiplex** data to processes itself.
- **Sync I/O:** the calling thread blocks; kernel puts it on the device's wait queue until the response arrives. **Async I/O:** thread continues right after issuing; later it checks, or the kernel notifies it (like polling vs interrupts). Flash only mimics async: blocking helper processes do the disk I/O.
- Block stack: POSIX → file system → **generic block layer** → driver → device. **Virtual file system (VFS)** hides different and remote file systems.

| VFS | What | On disk? |
| --- | --- | --- |
| File | Via file descriptor | Data blocks |
| inode | List of data blocks + metadata | Yes |
| dentry | One per path component (/users/ada = 3) | **No**, dentry cache |
| Superblock | FS layout map | Yes |

- ext2 block group: superblock | group descriptor | bitmaps | inodes | data. inode = 128 B.

### inode size and disk optimizations

```
P = pointers per block = block size / pointer size
max blocks = direct + P + P^2 + P^3; max file = max blocks x block size (P^3 dominates)
1 KB blocks, 4 B ptrs: P = 256 → ~16 GB
4 KB blocks: P = 1024; 12 + 2^10 + 2^20 + 2^30 blocks ≈ 2^30 x 2^12 = 2^42 B = 4 TB
8 KB blocks: P = 2048 → ~64 TB
Disk accesses: direct 2, single 3, double 4, triple 5
```

| Optimization | Idea | Tradeoff |
| --- | --- | --- |
| Buffer cache | Read/write in memory, flush later (fsync) | Loss on crash |
| I/O scheduling | Reorder to cut head movement | Data waits in memory |
| Prefetching | Fetch next blocks (locality) | Bandwidth |
| Journaling | Sequential log first, apply later (ext3/4) | Must apply log |

## P3L6 Virtualization

- Virtual machine (VM) = guest OS + apps + virtual resources. Virtual machine monitor (VMM)/hypervisor manages real hardware.
- **Popek & Goldberg:** efficient, isolated duplicate. **Fidelity, performance, safety/isolation.** Virtualizable if every sensitive instruction is privileged (traps). Quiz: VirtualBox yes; Java virtual machine (JVM), GameBoy emulator no.
- Benefits: consolidation, migration (availability, reliability), security, debugging, legacy OS.
- History: IBM mainframes, 1960s; lapsed as hardware got cheap (not inefficiency, not Windows); returned as servers ran 10-20% utilized and admin, power and cooling costs rose (~70% of information technology (IT) budget on opex, operating expenses).

KVM is the Kernel-based Virtual Machine.

| | Type 1 bare-metal | Type 2 hosted |
| --- | --- | --- |
| Bottom | Hypervisor | Host OS + VMM module |
| Drivers | Service VM (Xen dom0) or vendor (ESX) | Host OS |
| Examples | ESX, XenServer, Hyper-V | KVM (+QEMU), Fusion, VirtualBox, VMware Player |

- Need 3+ levels: apps < guest OS < hypervisor. Old x86: hypervisor ring 0, guest ring 1, apps ring 3. New: **root/non-root** x 4 rings (hypervisor root ring 0, guest OS non-root ring 0); guest privileged op → **VMexit**, return via **VMentry**.
- **Trap-and-emulate:** guest runs natively; a privileged instruction traps. Illegal op: punitive action (e.g. kill the VM). Legal op: hypervisor emulates the expected hardware response. Invisible to the guest.
- **Old x86 problem: 17 sensitive (lecture: 'privileged') instructions don't trap**, they fail silently from ring 1 (POPF/PUSHF interrupt flag). Hypervisor never sees it; guest thinks it worked.

| | Binary translation | Paravirtualization |
| --- | --- | --- |
| Guest OS | Unmodified (full virt) | Modified |
| How | Rewrite bad instructions dynamically per basic block, cache translations | **Hypercalls** to the hypervisor |
| Who | VMware | Xen |

> **Trap:** access to a swapped-out page traps in both binary translation (BT) and paravirtualization (PV). A PTE update traps only if the guest's page tables are write-protected.

### Memory virtualization

- Addresses: **virtual** (guest apps) → **physical** (guest kernel) → **machine** (real). Full virt: the guest must see contiguous physical memory starting at 0.
- Two page tables: guest virtual address (VA) → physical address (PA) and hypervisor PA → machine address (MA). Doing the first in software on every reference is too slow.
- **Shadow page table** (VA → MA), kept by the hypervisor and used by the MMU, transparent to the guest. Consistency: invalidate on context switch; write-protect guest page tables so new mappings trap and update the shadow.
- Paravirt: no contiguous-from-0 requirement; the guest registers its page tables (one table, used by hardware). Still no write permission, so each write traps; the guest **batches** updates in one hypercall.

### Devices and hardware (HW) support

| Device model | How | + | - |
| --- | --- | --- | --- |
| Passthrough (VMM bypass) | Guest driver touches the real device | Fastest | Hard sharing (exclusive), exact device, hard migration |
| Hypervisor-direct | Intercept + emulate, real driver in VMM | Decoupled, sharing, easy migration | Latency, VMM carries drivers (ESX) |
| Split driver | Front end (guest, modified) → back end (service VM, normal driver) | No emulation, central policy | Paravirt guests only |

- HW support (~2005): the 17 instructions now trap; root/non-root; per-vCPU (virtual CPU) virtual machine control structure (VMCS) lets some ops skip the exit; **extended page tables + tagged TLBs** (VM ID, no flush on world switch); multiqueue devices, interrupt routing.
- Split driver still relevant with HW support: the service VM centralizes device-sharing policy.

## P4L1 RPC

- Remote procedure call (RPC) = procedure-call IPC. Needs synchronous call semantics, type checking, cross-machine conversion, a higher-level protocol.
- **Steps:** register (server) → bind → call (client blocks) → marshal → send → receive (runtime dispatches to stub, access control) → unmarshal → actual call → result back.
- **Stub:** the client's call jumps into a generated stub that looks like the real procedure; it marshals args into a contiguous buffer. Server stub unmarshals and calls the real procedure.
- **Interface definition language (IDL)** (agnostic: External Data Representation (XDR); specific: Java Remote Method Invocation (RMI)) gives procedure names, arg and result types, and a **version**: clients find the most current server or the one matching them; allows incremental upgrades. IDL defines the interface only, not the implementation.
- **Registry:** distributed vs per-machine. **Pointers:** ban or serialize. **Failures:** catch-all error; timeout cause = "**any of the above**".

| Design choice | Sun RPC |
| --- | --- |
| Binding | Per-machine: **portmapper, port 111** (TCP + User Datagram Protocol (UDP)), rpcinfo -p |
| IDL | XDR (also the wire encoding) |
| Pointers | Serialized |
| Failures | Fixed retries, specific errors, timeout catch-all |

### Sun RPC and XDR

- `.x` file: program (service ID), version, procedure ID. Only **numbers** go on the wire.
- `rpcgen -C` → `.h`, `_clnt.c`, `_svc.c` (main registers), `_xdr.c`. You write `square_proc_1_svc` + a client calling `square_proc_1`. Bind: `clnt_create(host, PROG, VERS, "tcp")` → `CLIENT*`.
- `-C` returns `square_out *` (static, not thread safe). `-M` returns `enum clnt_stat` (caller supplies result). **`-M` does NOT make the server multithreaded.**
- XDR: `hyper` 64-bit int, `quadruple` 128-bit float, `opaque` raw bytes, `int a[80]` fixed, `int a<80>` variable, 80 = max (len + ptr struct), string = `char*`.
- Wire: transport hdr | RPC hdr (**service/program ID, procedure ID, version, request ID**) | data. Request ID detects repeated requests on retries; the reply carries the same header. Rules: **4-byte multiples, big-endian, 2's complement/Institute of Electrical and Electronics Engineers (IEEE) floating point**.

```
Variable array, n = actual length:
  memory (32-bit) = 4 len + 4 ptr + 4n; n = 5 → 28 B
  wire = 4 len + 4n (no ptr); n = 5 → 24 B
String "hello": memory 6 B (null); wire 4 + 5 + 3 pad = 12 B
```

- Java RMI: skeleton = server stub; Java is the IDL; transport layer + remote reference layer (unicast/broadcast).

## P4L2 Distributed File Systems

DFS is distributed file system.

| DFS model | + | - |
| --- | --- | --- |
| Replicated (all files everywhere) | Fault tolerance, load balance | Capped by one disk; writes complex |
| Partitioned (subset each) | Scales with size, simple writes | Failure loses a share; hotspots |
| Both | Size + resilience | |

```
3 machines x 100 files:
  replicated → 100 files total; 1 fails → 0% lost
  partitioned → 300 files total; 1 fails → 100/300 = 33%
N partitions, no replicas, 1 fails → lose 1/N of data (and of requests if load is even)
```

- Extremes: upload/download (fast, server blind) vs true remote (consistent, slow). Compromise: **cache blocks + check in**.
- **Stateless** server: self-contained requests, no caching/locking, just restart on crash (resilient). **Stateful**: caching, locking, incremental ops; must recover state.
- DFS coherence: client-driven or server-driven; on demand, periodic, or on open (not every write).

| Semantics | Rule |
| --- | --- |
| **UNIX** | Every write visible immediately |
| **Session** | Write back on close, check on open |
| **Periodic** | Push/invalidate every n sec (lease); flush()/sync() |
| **Immutable** | Never modify, create new |
| **Transactions** | Atomic groups of changes |

> **Trap:** Server-driven + session semantics: per-file state = **readers, current writers (plural), version**. Overlapping sessions can each write. "Current writer" (singular) is Sprite's structure and the wrong quiz answer here.

### NFS and Sprite

- **Network File System (NFS):** VFS → NFS client → RPC → NFS server → local FS. Server returns a **file handle**; **stale = file removed** (quiz; "server not responding" is an RPC error, not stale).
- v3 stateless, v4 stateful (caching, locking, **delegation** of a file to a client for a period, share reservations = RW lock with upgrade/downgrade).
- Flush on close, check on open, plus periodic checks 3 s files / 30 s dirs → quiz: **neither** pure session nor periodic.
- **Lease locks:** lock valid for a time period; the client must release or extend it. If the client fails, the lease expires and the server can give the lock to another client; the returning client knows it lost the lock and redoes its work.

| | UNIX | NFS | Sprite |
| --- | --- | --- | --- |
| Write visible | Immediately | On close (readers also check periodically) | Server pulls dirty blocks when another client opens |
| On open | | Check server | **Every open → server** |
| On close | | Flush | **No write-back** |
| Concurrent writers | Fine | No special handling | **Caching disabled** |

| Sprite trace observation | Decision |
| --- | --- |
| 33% writes | Cache, but write-through not enough |
| 75% of files open < 0.5 s | Session (write-on-close) too chatty |
| 20-30% of new data deleted in 30 s | Delayed write-back (30 s); dead data never sent |
| Sharing rare | Support, don't optimize |

- Sprite: write-back every 30 s of blocks unmodified for 30 s. Server per file: readers, **current writer**, cacheable, version. Client per file: cacheable?, cached blocks, timer per dirty block, version.

## P4L3 Distributed Shared Memory

- Distributed shared memory (DSM): every node owns memory, serves others, runs consistency. Benefit: cheap scale. Cost: remote is slow (remote direct memory access (RDMA) helps).
- HW DSM (NIC does it, expensive) vs SW (software) DSM (OS or runtime). Hybrid quiz: **prefetching** is left to software.
- Granularity: cache line/variable too fine; **page** (OS) or **object** (runtime) good. Coarser = **false sharing** (x, y on the same page).
- Access algorithms: **single reader, single writer (SRSW)** = just remote memory, no consistency problem. **Multiple readers, single writer (MRSW) / multiple readers, multiple writers (MRMW)**: reads must return the latest value and writes must be ordered.
- Metric = **access latency**. **Migration** fits only SRSW (and may not amortize); under MRMW it ping-pongs (thrashing). Use **caching + replication**; overhead grows with the number of replicas, so cap it.
- **Push** (eager, pessimistic, invalidate on write) vs **pull** (lazy, optimistic, periodic or on demand).
- Address = node ID + PFN → **home node** (fixed, tracks owner). **Owner** changes, drives consistency.
- **Global map** (ID → manager) **replicated**; **per-page metadata partitioned**. Mapping table allows changing the manager.
- MMU traps: invalid mapping → remote fetch; write-protected → coherence. Local non-shared: no overhead.

### Consistency models

| Model | Everyone must agree on | Test on a timeline |
| --- | --- | --- |
| **Strict** | Real-time order, instantly | Impossible in practice |
| **Sequential** | ONE order of all writes; each process's ops in program order | Can one interleaving explain every reader? |
| **Causal** | Order of causally linked writes only; concurrent writes may differ | Does any reader see B before A when A → B? |
| **Weak** | Nothing until the writer syncs, then the reader syncs | Guarantee only after both sync |

> **Trap:** Causal link A → B: the same process wrote A then B, OR a process READ A then WROTE B. Links chain. R_m1(0) = that reader has NOT seen the write yet. Each node has its own copy; updates travel as messages.

```
Timeline checklist:
1. One process's writes out of order? → not seq, not causal
2. Linked writes seen backwards? → not seq, not causal
3. Unrelated writes, readers disagree? → not seq (causal OK)
4. Weak: guarantee only after both sync
strict ⇒ sequential ⇒ causal
```

- Quiz 1 seq yes. Quiz 2 seq no, causal yes. Quiz 3 seq no, causal no (P1 read m2 then wrote m3). Quiz 4 weak yes (readers never synced). Quiz 5 causal no.

## P4L4 Datacenter Technologies

- Tiers: **presentation** (static), **business logic** (dynamic), **database**. Not necessarily separate processes. Middleware glues; IPC via RPC/RMI.
- Scale out behind a front end (boss-worker).

| Scale-out | Homogeneous | Heterogeneous |
| --- | --- | --- |
| Nodes | Do anything | Specialized |
| Front end | Simple (round robin) | Complex (parse request) |
| Caching | Poor locality | Good locality |
| Scaling | Add a bit of everything | Profile first; hotspots |

- Scale-out limits: management complexity, datacenter space; running your own stack tightens both → **cloud**.
- Cloud goals: **on-demand elastic, fine-grained pricing, professionally managed, API (application programming interface) access**. Works due to **law of large numbers** (peaks shift in time) + **economies of scale**. Billing = step function (S/M/L).
- Limits: hardware dependence, API lock-in, privacy/security, latency.
- Deployment: **public, private, hybrid, community**.

IaaS, PaaS and SaaS are infrastructure, platform and software as a service.

| Layer | IaaS | PaaS | SaaS |
| --- | --- | --- | --- |
| App + data | you | you | provider |
| Runtime, middleware, OS | you | provider | provider |
| Virt + hardware | provider | provider | provider |
| Example | EC2 | App Engine, Azure | Gmail |

```
P(at least one of n fails) = 1 - (1 - p)^n
p = 0.03: n = 10 → 26%; n = 100 → 95%
```

- Cloud reqs: **fungible** resources (without it the provider's economics fail; hides server generations), elastic resource management, scale, failures (timeouts, retry, replication, checkpoints), multi-tenancy performance isolation, security in 3 directions (tenant vs tenant, provider vs tenant, tenant vs platform).
- Enablers: virtualization, provisioning (Mesos, YARN), big data processing (MapReduce, Spark), storage (append-only DFS, NoSQL (non-relational databases), in-memory), software-defined slices, monitoring (Flume, CloudWatch).
- Big data stack: storage + processing, often caching, Structured Query Language (SQL) front end, analytics, streaming.

## Papers in final scope

OSTEP is Operating Systems: Three Easy Pieces; ISA is instruction set architecture.

| Lecture | Paper |
| --- | --- |
| P3L1 | Fedorova: CPI-based SMT scheduling, mix CPU + memory bound |
| P3L2/3/5 | No paper (OSTEP chapters only) |
| P3L4 | Anderson: spinlock alternatives, queueing lock |
| P3L6 | Popek & Goldberg: virtualizable ISA (sensitive ⊆ privileged); Rosenblum & Garfinkel: VMMs, BT vs PV |
| P4L1 | Birrell & Nelson: Implementing RPC |
| P4L2 | Nelson et al.: Caching in Sprite |
| P4L3 | Protic et al.: DSM: Concepts and Systems (survey) |
| P4L4 | None assigned; Brewer, "Lessons from Giant-Scale Services", is suggested reading |

## Practice final: selected questions

Q1, Q6 and Q8 (timeslices, page table size, inode size) are worked in the P3L1, P3L2 and P3L5 sections above.

| Q | Question | Answer and key reasoning |
| --- | --- | --- |
| 3 | Hardware counters: quad-core, shared bus, CPU instr 1 cycle, memory instr 4 cycles. Highest IPC? Highest CPI? | Highest IPC: all 4 cores run CPU instr in parallel → **4**. Highest CPI: all 4 cores issue memory instr, the bus serializes them, the last core waits 3 x 4 + its own 4 → **16**. |
| 5 | Spinlocks (write-invalidate): dynamic backoff delay vs test-and-test-and-set on latency, delay, contention? | **Latency: same** (a free lock exits the loop before delay() runs). **Delay: worse** (a thread mid-delay can't grab the freed lock right away). **Contention: better** (not everyone fires test-and-set at once, so fewer invalidations than TTAS's O(N^2)). |
| 7 | PIO: what does it stand for? Steps to send a network packet? | **Programmed I/O.** (1) CPU writes the **command register** to request a transmission. (2) CPU copies packet data into the **data registers**. (3) **Repeat** until the whole packet is sent (registers smaller than the packet). |
| 10 | DFS semantics: f = "a". P1 opens(w) t1, writes 'b' t2, closes t5. P2 opens(r) t3, reads t4. What does P2 read? | **UNIX: "ab"** (writes visible immediately). **NFS: "a"** (P1 hasn't closed, so no flush; P2's open at t3 got "a"). **Sprite: "ab"** (P2's open goes to the server, which pulls P1's dirty blocks and disables caching). |
| 11 | Consistency (all on m1): P1: W(1) R(2) W(3). P2: W(2) R(1) W(4) R(4) R(3). P3: R(3) R(2). Which processors see causally consistent reads? Execution causal? | Links: 1→3, 2→3 (P1 read 2 then wrote 3), 2→4, 1→4 (P2 read 1 then wrote 4). P1 OK, P2 OK (4 and 3 unrelated). P3 reads 3 then 2, but 2→3, so it goes backwards. **P1 and P2. Not causally consistent.** |
| 12 | Image store: 30 M users x 2,000 photos x 500 KB. Replication or partitioning? 10 servers, 1 crashes: % requests failed? | Total = 3x10^7 x 2x10^3 x 5x10^5 B = 3x10^16 B = **30 PB**, too big for one machine, so **partitioning**. Pure partitioning, evenly spread: 1 of 10 down → **10%** fail (0% if each partition is also replicated). |
