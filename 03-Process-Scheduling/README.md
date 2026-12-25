# ⚙️ 03 — Process Scheduling

> [← Previous: Booting](../02-Booting-of-Computer-System/README.md) | [Back to Hub](../README.md) | [Next: Threads, Sync & Deadlocks →](../04-Threads-Sync-and-Deadlocks/README.md)

## 1. Process Memory Layout & PCB Block Diagram

A **program** is a passive executable stored on disk; a **process** is an active program in execution with allocated resources.

```mermaid
flowchart LR
    subgraph Mem["Process Address Space (RAM)"]
        direction TB
        S["Stack ↓<br/>(Function args, local vars, return addr)"]
        H["Heap ↑<br/>(Dynamic memory: malloc() / new)"]
        D["Data & BSS<br/>(Global & static variables)"]
        T["Text<br/>(Read-only machine code)"]
        S ~~~ H ~~~ D ~~~ T
    end

    subgraph PCB["Process Control Block (PCB / task_struct)"]
        direction TB
        P1["PID, PPID & Process State"]
        P2["Program Counter & CPU Registers"]
        P3["Scheduling Info (Priority, Queues)"]
        P4["Memory Maps (Page Table / Base-Limit)"]
        P5["Accounting & Open File Descriptors"]
        P1 ~~~ P2 ~~~ P3 ~~~ P4 ~~~ P5
    end

    Mem <--> PCB

    style T fill:#0f766e,stroke:#0d9488,color:#ffffff
    style P1 fill:#1d4ed8,stroke:#2563eb,color:#ffffff
```

---

## 2. 7-State Process Transition Model

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Ready : Admitted (Long-Term Scheduler)
    Ready --> Running : Dispatch (Short-Term Scheduler)
    Running --> Ready : Quantum Expired / Preempted
    Running --> Waiting : I/O or Event Wait
    Waiting --> Ready : I/O or Event Complete
    Running --> Terminated : exit() / abort()
    Terminated --> [*]

    Ready --> SuspendedReady : Swap Out (Medium-Term Scheduler)
    SuspendedReady --> Ready : Swap In
    Waiting --> SuspendedBlocked : Swap Out
    SuspendedBlocked --> Waiting : Swap In
    SuspendedBlocked --> SuspendedReady : Event Complete
```

### Three Types of Schedulers
| Scheduler | Frequency | Primary Goal |
| :--- | :--- | :--- |
| **Long-Term (Job)** | Slow (sec/min) | Controls **degree of multiprogramming** (New → Ready) |
| **Short-Term (CPU)** | Very fast (ms) | Selects next Ready process to run on CPU (Ready → Running) |
| **Medium-Term (Swapper)** | Moderate | Swaps processes out/in to balance memory & CPU load |

> [!NOTE]
> - **Zombie Process:** Terminated process whose exit entry remains in the process table because its parent hasn't called `wait()`.
> - **Orphan Process:** Running child whose parent terminated early (adopted by `init`/`systemd` PID 1).

---

## 3. Context Switch Sequence

```mermaid
sequenceDiagram
    participant P0 as Process P0
    participant OS as OS Kernel (Dispatcher)
    participant P1 as Process P1

    Note over P0: Executing in User Mode
    P0->>OS: Timer Interrupt / System Call
    OS->>OS: Save P0 state (PC, regs, flags) → PCB₀
    OS->>OS: Load P1 state from PCB₁ → CPU regs
    OS-->>P1: Switch to User Mode & Resume P1
    Note over P1: Executing in User Mode
```

---

## 4. Scheduling Criteria & Formulas

* **Turnaround Time (TAT)** $= \text{Completion Time (CT)} - \text{Arrival Time (AT)}$
* **Waiting Time (WT)** $= \text{TAT} - \text{Burst Time (BT)}$
* **Response Time (RT)** $= \text{First CPU Start Time} - \text{AT}$
* **Exponential Burst Prediction (SJF):** $\tau_{n+1} = \alpha t_n + (1 - \alpha)\tau_n$

---

## 5. Worked Gantt Charts (`P1 = 24 ms`, `P2 = 3 ms`, `P3 = 3 ms`, all `AT = 0`)

### FCFS (Non-Preemptive — Convoy Effect)
```mermaid
gantt
    title FCFS Scheduling (Avg. WT = 17.0 ms | Avg. TAT = 27.0 ms)
    dateFormat X
    axisFormat %s
    P1 (24 ms) : 0, 24
    P2 (3 ms)  : 24, 27
    P3 (3 ms)  : 27, 30
```
| Process | BT | CT | TAT | WT |
| :---: | :---: | :---: | :---: | :---: |
| **P1** | 24 | 24 | 24 | 0 |
| **P2** | 3 | 27 | 27 | 24 |
| **P3** | 3 | 30 | 30 | 27 |
| **Average** | — | — | **27.0 ms** | **17.0 ms** |

### SJF (Non-Preemptive — Minimum Avg. WT)
```mermaid
gantt
    title SJF Scheduling (Avg. WT = 3.0 ms | Avg. TAT = 13.0 ms)
    dateFormat X
    axisFormat %s
    P2 (3 ms)  : 0, 3
    P3 (3 ms)  : 3, 6
    P1 (24 ms) : 6, 30
```
| Process | BT | CT | TAT | WT |
| :---: | :---: | :---: | :---: | :---: |
| **P2** | 3 | 3 | 3 | 0 |
| **P3** | 3 | 6 | 6 | 3 |
| **P1** | 24 | 30 | 30 | 6 |
| **Average** | — | — | **13.0 ms** | **3.0 ms** |

### Round Robin (`q = 4 ms`)
```mermaid
gantt
    title Round Robin (q = 4 ms | Avg. WT = 5.67 ms | Avg. TAT = 15.67 ms)
    dateFormat X
    axisFormat %s
    P1 : 0, 4
    P2 : 4, 7
    P3 : 7, 10
    P1 : 10, 14
    P1 : 14, 18
    P1 : 18, 22
    P1 : 22, 26
    P1 : 26, 30
```
| Process | BT | CT | TAT | WT |
| :---: | :---: | :---: | :---: | :---: |
| **P1** | 24 | 30 | 30 | 6 |
| **P2** | 3 | 7 | 7 | 4 |
| **P3** | 3 | 10 | 10 | 7 |
| **Average** | — | — | **15.67 ms** | **5.67 ms** |

### Full Algorithm Comparison
| Algorithm | Preemptive? | Starvation? | Key Strength |
| :--- | :---: | :---: | :--- |
| **FCFS** | No | No | Simple, zero overhead |
| **SJF** | No | Yes | Optimal non-preemptive avg. WT |
| **SRTF** | Yes | Yes | Optimal preemptive avg. WT |
| **Priority** | Both | Yes (**Aging** fixes) | Respects task urgency |
| **Round Robin** | Yes | No | Fair, great interactive response |
| **HRRN** | No | No | Response Ratio $= (W + S) / S$ balances short & long |
| **MLFQ** | Yes | No (with boost) | Used in real OSes; adapts to CPU vs I/O bursts |

---

## 6. Interprocess Communication (IPC)

```mermaid
flowchart LR
    subgraph SM["Shared Memory (Fastest — Zero Copy)"]
        A1["Process A"] <--> SHM["Shared RAM Region"] <--> B1["Process B"]
    end
    subgraph MP["Message Passing (Safer for Distributed)"]
        A2["Process A"] -- "send()" --> K["Kernel Mailbox / Pipe"] -- "receive()" --> B2["Process B"]
    end
```

---

## 7. Exam Self-Check Quizzes

<details>
<summary><b>Q1: Why is SJF called provably optimal for average waiting time?</b></summary>

Moving a short process before a long process decreases the waiting time of the short process **more** than it increases the waiting time of the long process.
</details>

<details>
<summary><b>Q2: What happens if Round Robin's quantum <code>q</code> is too small vs too large?</b></summary>

Too small → excessive **context-switch overhead** lowers CPU throughput. Too large → RR degenerates into **FCFS** and response time suffers.
</details>

<details>
<summary><b>Q3: What is the Convoy Effect?</b></summary>

In FCFS, several short I/O-bound processes get stuck waiting behind one very long CPU-bound process, spiking average waiting time and lowering device utilization.
</details>

<details>
<summary><b>Q4: How does a Multilevel Feedback Queue (MLFQ) separate I/O-bound from CPU-bound jobs?</b></summary>

All jobs start in the highest-priority queue. Jobs that use their full quantum (CPU-bound) are demoted to lower queues with longer quanta; jobs that block for I/O early stay in high-priority queues for fast responsiveness.
</details>
