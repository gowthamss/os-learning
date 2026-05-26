# OS Learning Notes
**Started**: 2026-05-07  
**Purpose**: Complete reference of everything covered in our OS learning journey — explanations, analogies, questions, and answers.

---

# Chapter 1: Foundations — What is an OS, Program, Process, Context

## Why the Operating System Exists

Before any term, we started with the problem the OS was invented to solve.

You have one very fast worker — the CPU. It can do calculations billions of times per second. But your computer runs hundreds of things at the same time: browser, music player, Slack, antivirus. They all want the CPU's attention simultaneously.

**Who decides who gets to use the CPU and when?**  
**Who makes sure one program's memory doesn't overwrite another's?**

That's the Operating System's job. It is the manager of all hardware resources — CPU time, memory, disk, network — and it gives programs a fair, isolated, safe environment to run in.

---

## The CPU: What It Actually Does

The CPU does exactly **one thing at a time**: it reads an instruction, executes it, reads the next instruction, executes it... in a loop, forever, billions of times per second.

```
fetch instruction → execute → fetch next → execute → ...
```

There's no magic. Just that loop.

---

## Program vs Process

This is the foundational distinction everything else builds on.

| | Program | Process |
|---|---|---|
| **What it is** | A file sitting on disk (e.g., `chrome.exe`) | That program *currently running* in memory |
| **Analogy** | A recipe written on paper | Actually cooking that recipe right now |
| **State** | Static, doesn't change | Dynamic — has memory, CPU state, open files |
| **Copies** | One file on disk | Can have many processes from the same file |

You can open Chrome 3 times. Same program file. 3 separate processes. Each has its own memory, its own "life."

### What a Process Actually Contains

When the OS creates a process, it allocates this memory layout:

```
┌─────────────────────┐
│       Stack         │  ← function calls, local variables
├─────────────────────┤
│         ↓           │
│    (empty space)    │
│         ↑           │
├─────────────────────┤
│        Heap         │  ← dynamically allocated memory (malloc, new)
├─────────────────────┤
│   Data / Globals    │  ← global variables
├─────────────────────┤
│       Code          │  ← the actual instructions (from the .exe file)
└─────────────────────┘
```

Plus the OS tracks: which files the process has open, what CPU registers it was last using, its current state (running? waiting? sleeping?).

---

## Context

**Context** = the complete snapshot of what a process was doing at a specific moment, sufficient to resume it exactly where it left off.

**Analogy**: You're reading a book and your phone rings. You put a bookmark in, noting the page, paragraph, even the word you were on. That bookmark is the context. When you return, you restore the context and continue as if nothing happened.

For a CPU, the context of a process is:
- The value of all CPU registers
- The current instruction pointer (which line of code were we on?)
- The stack state

A **context switch** is when the OS:
1. Pauses one process
2. Saves its context
3. Loads another process's context
4. Runs that process

This happens hundreds of times per second, which is why it *feels* like everything runs simultaneously — even on a single CPU core.

---

## Knowledge Check #1

**Question asked**: "In your own words, can you tell me the difference between a program and a process? And what does context mean to you now?"

**Your answer**: "A program is a set of instructions for the CPU to execute. A process is a kind of operation where the CPU executes the program. A context is a snapshot of a process that is currently executing."

**Feedback**: 
- Program — perfect.
- Process — close, but sharpened: a process isn't just "the CPU executing" — it's the **living instance** of a program. It has its own memory, open files, state. The CPU *works on* a process, but the process exists even when the CPU isn't actively running it (e.g., while waiting for a file to load).
- Context — good, with one addition: it's a snapshot that lets the process **resume** exactly where it left off. The *purpose* of saving context is restoration.

---

# Chapter 2: Threads — A Process Within a Process

## The Problem Threads Solve

A process is a living instance of a program with its own memory. But what if one program needs to do multiple things at the same time?

Example: Your browser is simultaneously:
- Downloading a file
- Rendering a webpage
- Listening for keyboard input
- Playing a YouTube video

If it were one process doing one thing at a time, downloading a file would freeze your entire browser. The solution is **threads**.

---

## What is a Thread?

A thread is a **unit of execution inside a process**.

A process can have one thread (doing one thing) or many threads (doing many things "simultaneously").

```
┌──────────────────────────────────────────┐
│              PROCESS (Chrome)            │
│                                          │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  │
│  │Thread 1 │  │Thread 2 │  │Thread 3 │  │
│  │(render) │  │(network)│  │(audio)  │  │
│  └─────────┘  └─────────┘  └─────────┘  │
│                                          │
│  [  shared memory / heap / open files  ] │
└──────────────────────────────────────────┘
```

All threads inside the same process **share the same memory**. That's the critical difference from processes.

---

## Process vs Thread — Side by Side

| | Process | Thread |
|---|---|---|
| **Memory** | Own private memory | Shares memory with sibling threads |
| **Creation cost** | Heavy (OS allocates everything fresh) | Light (just a new execution path) |
| **Isolation** | Fully isolated — one crash doesn't affect others | Not isolated — one bad thread can corrupt shared memory |
| **Communication** | Hard (needs special IPC mechanisms) | Easy (they share the same memory) |
| **Analogy** | Separate restaurants | Different chefs working in the same kitchen |

### The Restaurant Analogy

- The **process** is the entire kitchen operation — the building, the equipment, the pantry, the staff.
- **Threads** are individual chefs inside that kitchen.
- They all share the same pantry (memory). Chef A and Chef B can both grab the salt.
- But if Chef A spills something on the floor, Chef B can slip on it. That's the danger of shared memory.
- Two separate restaurants (two processes) don't affect each other's kitchens at all.

---

## The Superpower and the Danger of Threads

- **Superpower**: cheap communication, low overhead — threads can share data instantly
- **Danger**: two threads modifying the same data at the same time = disaster (called a **race condition** — covered later)

---

## Real-World Example: Chrome's Process-Per-Tab Design

Chrome gives each tab its **own process**, not just a thread.

Why? Isolation. If one tab crashes, it's one process dying — it doesn't take down the entire browser. With threads, one bad thread can corrupt the whole process's memory.

This is a deliberate trade-off: more memory usage, in exchange for crash isolation.

You can verify this in Task Manager (Details tab) — search for `chrome.exe` and you'll see many rows. Each row is a separate process.

---

## Knowledge Check #2

**Question asked**: "If I open two separate Chrome windows and each has 10 tabs, what does that look like in terms of processes and threads?"

**Your answer**: "That is two Chrome instances running separately, each having its own memory. And then each tab's work can be processed by different threads in each instance's memory."

**Feedback**: Exactly right. Two separate processes each with their own memory. With Chrome's actual design, each tab is its own process too — so it's potentially dozens of processes, not just two.

---

# Chapter 3: Parallelism vs Concurrency

## Concurrency — Managing Multiple Things

**Concurrency** means a system is managing multiple tasks, but not necessarily running them at the exact same instant.

On a **single CPU core**, only one thread can execute at any given nanosecond. But the OS rapidly context-switches between threads so fast that it *appears* simultaneous to humans.

```
Time ──────────────────────────────────────►

Thread A: ████░░░░████░░░░████░░░░
Thread B: ░░░░████░░░░████░░░░████

(only one runs at a time, but they take turns rapidly)
```

**One worker. Many tasks. Taking turns.**

---

## Parallelism — Actually Simultaneous

**Parallelism** requires multiple CPU cores. Two threads literally execute at the exact same nanosecond on two different cores.

```
Time ──────────────────────────────────────►

Core 1 → Thread A: ████████████████████
Core 2 → Thread B: ████████████████████

(both genuinely running at the same time)
```

**Multiple workers. Multiple tasks. Truly simultaneous.**

---

## Concurrency vs Parallelism — Side by Side

| | Concurrency | Parallelism |
|---|---|---|
| **Cores needed** | 1 is enough | Needs 2+ |
| **Simultaneous?** | No — taking turns very fast | Yes — truly at the same time |
| **Analogy** | One chef switching between 3 dishes | 3 chefs each cooking one dish |
| **About** | *Structure* — how tasks are organized | *Execution* — how tasks physically run |

---

## How This Plays Out in Reality

Your computer has, say, 8 cores. But 300 threads are running across all your apps. Those 300 threads are **concurrent** (managed by the OS via context switches), but at any moment only 8 are **parallel** (truly running simultaneously — one per core).

The OS scheduler decides which 8 of those 300 threads get a core right now, and rotates them constantly.

---

## Knowledge Check #3

**Question asked**: "What's the key difference between concurrency and parallelism? And which one requires more hardware?"

**Your answer**: "Concurrency is one person working on two things alternating between the two tasks and completes them. Parallelism is running the two tasks at exactly the same time but with higher resources. Parallelism requires more hardware."

**Feedback**: Nailed it. Exactly right.

---

# Chapter 4: CPU Scheduling — The OS as Traffic Controller

## The Problem It Solves

There are hundreds of threads competing for a small number of CPU cores. The **scheduler** (part of the OS kernel) decides who runs when.

With 8 cores and 300 threads: at any moment, 292 threads are waiting. The scheduler answers:
- Which thread gets a core right now?
- For how long?
- What happens when its time is up?

---

## Time Slices (Quantum)

The OS gives each thread a small window of CPU time called a **time slice** (also called a **quantum**) — typically 1–20 milliseconds.

When the time slice expires, the OS **preempts** (forcefully pauses) the thread, saves its context, picks the next thread, loads its context, and runs it. This is a context switch.

```
ms:   0    5    10   15   20   25   30
      ├────┼────┼────┼────┼────┼────┤
Core1: [A] [B] [C] [A] [B] [C] [A]
```

Thread A, B, C each get 5ms turns. On a human timescale this looks simultaneous.

---

## Thread States — The Lifecycle

A thread is not always running. At any moment it's in one of these states:

```
         ┌─────────────────────────────┐
         ▼                             │
      [NEW] ──► [READY] ──► [RUNNING] ─┘
                  ▲              │
                  │              ▼
                  └──── [WAITING/BLOCKED]
                                 │
                          (waiting for I/O,
                           a file, network,
                           user input...)
```

| State | Meaning |
|---|---|
| **Ready** | Thread is ready to run, waiting for a CPU core |
| **Running** | Thread is actually executing on a core right now |
| **Blocked/Waiting** | Thread is paused, waiting for something external (disk, network, user input) |

**Key insight**: A blocked thread does not waste CPU time. The scheduler gives that core to a ready thread. When the I/O finishes, the thread moves back to Ready.

---

## Why Blocking Matters for Real Code

This is why your computer can download a file and scroll a webpage "at the same time" even on one core — the download thread is mostly **blocked** (waiting for network packets), so the UI thread gets the core.

```python
# BLOCKING — thread sits in WAITING state doing nothing
data = read_file("huge_file.txt")
process(data)
```

```python
# NON-BLOCKING / async — thread goes back to READY, does other work
data = await read_file("huge_file.txt")
process(data)
```

The `async/await` pattern in Python and JavaScript exists entirely because of this — to avoid wasting a thread sitting blocked doing nothing.

---

## Scheduling Priorities

Not all threads are equal. The scheduler assigns **priority levels**. Higher priority = more CPU time and jumps the queue.

Examples in your OS right now:
- Mouse cursor movement = very high priority (must feel instant)
- Background antivirus scan = low priority (doesn't need to feel fast)

---

## Knowledge Check #4

**Question asked**: "If a thread is waiting for a network response, what state is it in? And what is the CPU doing during that wait?"

**Your answer**: "It is waiting and blocking."

**Feedback**:
- Thread state — correct. It is in the **Blocked/Waiting** state.
- CPU — missed: the CPU is **not idle**. The scheduler immediately assigns that core to another Ready thread. The CPU keeps doing useful work. The blocked thread sits in the waiting queue until the network response arrives, then the OS moves it back to Ready.
- Key takeaway: **blocking a thread never blocks the CPU**. The OS always keeps every core busy.

---

# Summary: Concept Map So Far

```
Operating System
│
├── Manages: CPU, Memory, Disk, Network
│
├── PROGRAM  →  static file on disk (instructions)
│
├── PROCESS  →  living instance of a program
│   ├── Has: code, heap, stack, data, open files
│   ├── Has: one or more THREADS
│   └── Fully isolated from other processes
│
├── THREAD   →  unit of execution inside a process
│   ├── Shares memory with sibling threads
│   ├── States: Ready → Running → Blocked → Ready
│   └── Danger: race conditions (shared memory)
│
├── CONTEXT  →  snapshot of a thread's state (registers, instruction pointer)
│   └── Saved/restored during CONTEXT SWITCH
│
├── CONCURRENCY  →  managing multiple tasks on 1+ cores (taking turns)
│
├── PARALLELISM  →  truly simultaneous execution on multiple cores
│
└── SCHEDULER  →  OS component that decides which thread runs when
    ├── Uses TIME SLICES (quantum) to give each thread a turn
    └── Uses PRIORITIES to rank threads
```

---

---

# Sidebar: How Many Threads Per Core?

**User question**: "If I have 8 cores, how many threads does each core handle and what does it depend on?"

## Physical Reality: 1 Thread Per Core, Per Nanosecond

At any given nanosecond, a single core executes **exactly one thread**. Hardware constraint — a core has one set of registers, one instruction pipeline.

8 cores = **8 threads running in true parallel** at any instant.

## Hyper-Threading / SMT Changes This

Modern Intel CPUs have **Hyper-Threading** (AMD calls it **SMT — Simultaneous Multi-Threading**). One physical core appears as **2 logical cores** to the OS.

The core shares its execution units between 2 hardware threads — when one thread stalls (e.g., waiting for memory), the other uses the idle execution units.

```
Physical Core 1  →  Logical Core 1  +  Logical Core 2
Physical Core 2  →  Logical Core 3  +  Logical Core 4
...
Physical Core 8  →  Logical Core 15 + Logical Core 16
```

A typical "8-core" Intel CPU with Hyper-Threading = **16 logical processors** visible to Windows.

## How Many Threads Can Exist in Total?

Thousands. The OS isn't limited to 8 or 16 threads total — it juggles them across cores using time slices. A typical Windows machine has 1000–3000 threads running across all processes at any moment.

## What Parameters Determine Thread Distribution?

| Parameter | Effect |
|---|---|
| **Hardware threads per core** | 1 (no SMT) or 2 (Hyper-Threading) — set by CPU manufacturer |
| **Number of cores** | More cores = more true parallelism |
| **Thread state** | Only **Ready** threads compete for cores. Blocked threads consume no CPU |
| **Thread priority** | Higher priority threads get cores first and more frequently |
| **Scheduler algorithm** | OS decides fairness, starvation prevention, latency vs throughput |
| **Workload type** | CPU-bound vs I/O-bound threads behave very differently |

## The Practical Insight

**CPU-bound threads** (heavy calculations, never blocking): all 8 cores stay maxed out. Adding a 9th thread doesn't help — it just creates contention.

**I/O-bound threads** (lots of waiting/blocking): you can have far more threads than cores efficiently, because most threads are blocked at any given moment, leaving cores free for ready ones.

This is why a web server can handle thousands of simultaneous connections on 8 cores — most of those threads are blocked waiting for network I/O.

---

---

# Chapter 5: Threads in Depth — Representation, Creation, Management

## What Actually Makes a Thread a Thread

At the lowest level, a thread is just three things that belong to it alone:

```
┌─────────────────────────────────┐
│         THREAD'S PRIVATE STATE  │
│                                 │
│  1. Stack       (its own)       │
│  2. Registers   (its own)       │
│  3. Instruction Pointer (its own│
└─────────────────────────────────┘
```

Everything else — code, heap, global variables, open files — is **shared** with the process and all sibling threads.

## Why Its Own Stack?

Every function call pushes a **frame** onto the stack — local variables, return address, arguments. If two threads shared a stack, their function calls would collide and corrupt each other.

Each thread gets its own chunk of memory as its stack (typically 1–8 MB).

```
PROCESS MEMORY
┌──────────────────────────────────┐
│           CODE  (shared)         │
├──────────────────────────────────┤
│           HEAP  (shared)         │
├────────────────┬─────────────────┤
│  Thread 1      │  Thread 2       │
│  Stack         │  Stack          │
│  [frame: main] │  [frame: main]  │
│  [frame: foo ] │  [frame: bar ]  │
└────────────────┴─────────────────┘
```

## The Thread Control Block (TCB)

The OS tracks each thread with a **Thread Control Block (TCB)** — a kernel data structure.

```
TCB for Thread #4217
┌────────────────────────────┐
│ Thread ID (TID): 4217      │
│ State: READY               │
│ Priority: 5                │
│ Instruction Pointer: 0x3F2A│  ← where to resume execution
│ Stack Pointer: 0xAFF200    │  ← top of this thread's stack
│ Registers: [r1=3, r2=7...] │  ← all CPU register values
│ Belongs to Process: PID 88 │
└────────────────────────────┘
```

During a context switch:
1. OS copies CPU's current registers → into the running thread's TCB
2. OS picks the next thread
3. OS copies that thread's TCB registers → into the CPU

The CPU doesn't "know" about threads — it just has registers. The OS swaps those register values in and out.

## How a Thread is Created — Step by Step

When your code calls `new Thread(fn).start()` or `pthread_create(...)`:

```
1. OS allocates a new stack in memory (e.g., 2MB chunk)
2. OS creates a new TCB
3. TCB's instruction pointer is set to your thread function (fn)
4. TCB's stack pointer points to the new stack
5. TCB state is set to READY
6. TCB is added to the scheduler's queue
7. Scheduler picks it up on its next turn
```

The thread doesn't run immediately — it joins the queue and waits for the scheduler.

## Kernel Threads vs User Threads

### Kernel Threads
- OS kernel knows about them and schedules them directly
- A blocking call only blocks that one thread
- Creating them requires a system call (crosses into kernel mode — slower)

### User Threads (Green Threads / Coroutines / Goroutines)
- Managed by a library or runtime in user space
- OS kernel doesn't know they exist — sees only one kernel thread
- Much cheaper to create — no system call, just allocate stack in user memory
- Problem: if one blocks on I/O, the entire kernel thread blocks

```
KERNEL-THREAD MODEL          USER-THREAD MODEL
                             (Go goroutines, Python asyncio)

[Core 1]  [Core 2]           [Core 1]  [Core 2]
   |          |                  |          |
[KT-1]    [KT-2]             [KT-1]    [KT-2]
                              / | \      / | \
                            UT1 UT2 UT3 UT4 UT5 UT6
```

Go goroutines, Python asyncio coroutines, and Java virtual threads (Java 21+) are user-thread-like. You can spawn millions — the runtime multiplexes them onto a small pool of kernel threads.

## Thread Creation in Code

```python
# Python — kernel thread
import threading
t = threading.Thread(target=my_task)
t.start()   # OS creates TCB, allocates stack, adds to scheduler
t.join()    # wait for thread to finish
```

```go
// Go — goroutine (user-space, ~2KB stack, multiplexed by Go runtime)
go myTask()  // almost free — not a kernel thread
```

## The Full Lifecycle

```
YOUR CODE calls thread_create(fn)
        │
        ▼
   SYSTEM CALL → crosses into kernel mode
        │
        ▼
   OS allocates STACK in process memory
        │
        ▼
   OS creates TCB (TID, state=READY, IP=fn, SP=new stack)
        │
        ▼
   TCB added to SCHEDULER QUEUE
        │
        ▼
   Scheduler picks it → copies TCB registers into CPU → thread runs
        │
        ▼
   Thread calls functions → stack grows/shrinks
        │
        ▼
   Thread finishes → TCB destroyed → stack memory freed
```

## Knowledge Check #5

**Question asked**: "What are the three things private to each thread? What does the OS store in the TCB to allow a thread to resume after a context switch?"

**Your answer**: "The three things are stack, registers, and instruction pointer. The OS stores the instruction pointer in the TCB."

**Feedback**:
- Three private things — perfect.
- TCB for resumption — partially right. The instruction pointer alone isn't enough. The TCB must store **all three**: instruction pointer (where to resume), all register values (computation state — intermediate results, counters), and the stack pointer (where the thread's stack top is). Restoring only the IP would resume at the right line but with garbage values everywhere.

---

# Topics Still Ahead

- [ ] Race conditions
- [ ] Synchronization: mutex, semaphore, monitors
- [ ] Deadlocks
- [ ] Memory management & virtual memory
- [ ] System calls
- [ ] Interrupts
- [ ] I/O and blocking in depth
