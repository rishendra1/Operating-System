# 🧵 04 — Threads, Synchronization & Deadlocks

> [← Previous: Process Scheduling](../03-Process-Scheduling/README.md) | [Back to Hub](../README.md) | [Next: Memory & Virtual Memory →](../05-Memory-and-Virtual-Memory/README.md)

## 1. Process vs. Thread & Multithreading Models

Threads within the same process **share** `Text`, `Data`, `Heap`, and open files, while each thread has its own **`PC`, registers, and `Stack`**.

```mermaid
flowchart LR
    subgraph M2O["Many-to-One"]
        U1["User T1"] --> K1["1 Kernel Thread"]
        U2["User T2"] --> K1
    end
    subgraph O2O["One-to-One (Linux / Windows)"]
        U3["User T1"] --> K2["Kernel T1"]
        U4["User T2"] --> K3["Kernel T2"]
    end
    subgraph M2M["Many-to-Many"]
        U5["User T1"] --> K4["Kernel T1"]
        U6["User T2"] --> K4
        U6 --> K5["Kernel T2"]
    end
```

### Amdahl's Law (Max Parallel Speedup)
$$\text{Speedup} \le \frac{1}{S + \frac{1 - S}{N}}$$
* **Worked Example:** If 25% of a program is strictly serial ($S = 0.25$) and you run on $N = 4$ cores:
  $$\text{Speedup} \le \frac{1}{0.25 + \frac{0.75}{4}} = \frac{1}{0.4375} \approx \mathbf{2.29\times}$$

---

## 2. Critical-Section Problem & Solutions

```mermaid
flowchart LR
    E["Entry Section<br/>(lock / wait(S))"] --> CS["Critical Section<br/>(Access shared data)"]
    CS --> X["Exit Section<br/>(unlock / signal(S))"]
    X --> R["Remainder Section"]
    R --> E

    style CS fill:#b45309,stroke:#d97706,color:#ffffff
```

| Requirement | Definition |
| :--- | :--- |
| **Mutual Exclusion** | At most one thread inside CS at any instant |
| **Progress** | If CS is empty, selection of next thread cannot be postponed indefinitely |
| **Bounded Waiting** | Upper bound on how many times others can enter CS before a waiting thread does |

### Software & Hardware Solutions
* **Peterson's Algorithm (2 processes):** Uses `flag[2]` and `turn` to satisfy all three requirements.
* **Hardware Atomic Instructions:** `test_and_set()` and `compare_and_swap()` (CAS) execute indivisibly at the CPU level.
* **Mutex Lock:** Binary lock with **ownership** (only locker can unlock).
* **Counting Semaphore:** Integer counter `S` accessed via atomic `wait(S)` (`S--`) and `signal(S)` (`S++`).
* **Monitor:** High-level language construct bundling shared data, mutually exclusive procedures, and condition variables (`wait`/`signal`).

---

## 3. Classical Synchronization Problems

| Problem | Tools Used | Deadlock/Starvation Fix |
| :--- | :--- | :--- |
| **Bounded-Buffer (Producer-Consumer)** | `mutex=1`, `empty=n`, `full=0` | Acquire `empty`/`full` **before** `mutex`! |
| **Readers-Writers** | `rw_mutex=1`, `mutex=1`, `read_count=0` | First reader locks `rw_mutex`; last reader unlocks it |
| **Dining Philosophers** | 5 chopstick semaphores | Allow ≤4 seated, atomic pickup, or odd/even asymmetry |

---

## 4. Deadlocks & Banker's Algorithm

> [!IMPORTANT]
> **All 4 Coffman Conditions must hold simultaneously for deadlock:**
> 1. **Mutual Exclusion** — At least one non-shareable resource.
> 2. **Hold and Wait** — Process holds ≥1 resource while waiting for more.
> 3. **No Preemption** — Resources cannot be forcibly revoked.
> 4. **Circular Wait** — Closed cycle of processes waiting on each other.

```mermaid
flowchart LR
    subgraph RAG["Resource-Allocation Graph (Cycle = Deadlock for 1 Instance)"]
        P1(("P1")) -- "requests" --> R1["R1"]
        R1 -- "held by" --> P2(("P2"))
        P2 -- "requests" --> R2["R2"]
        R2 -- "held by" --> P1
    end

    subgraph Banker["Banker's Safety Algorithm"]
        B1["Need = Max - Alloc"] --> B2["Find Pi: Finish[i]=false & Need ≤ Work"]
        B2 --> B3["Work += Alloc[i], Finish[i]=true"]
        B3 --> B4{"All Finished?"}
        B4 -- "Yes" --> S1["✅ SAFE STATE"]
        B4 -- "No" --> S2["⚠️ UNSAFE STATE"]
    end

    style S1 fill:#059669,stroke:#10b981,color:#ffffff
    style S2 fill:#b91c1c,stroke:#dc2626,color:#ffffff
```

### Step-by-Step Banker's Algorithm Trace (`Available = [3, 3, 2]`)
| Process | Allocation `(A,B,C)` | Max `(A,B,C)` | Need `(Max - Alloc)` |
| :---: | :---: | :---: | :---: |
| **P0** | `0, 1, 0` | `7, 5, 3` | `7, 4, 3` |
| **P1** | `2, 0, 0` | `3, 2, 2` | `1, 2, 2` |
| **P2** | `3, 0, 2` | `9, 0, 2` | `6, 0, 0` |
| **P3** | `2, 1, 1` | `2, 2, 2` | `0, 1, 1` |
| **P4** | `0, 0, 2` | `4, 3, 3` | `4, 3, 1` |

1. **`P1`** runs (`Need [1,2,2] ≤ Work [3,3,2]`) → `Work = [3,3,2] + [2,0,0] = [5,3,2]`
2. **`P3`** runs (`Need [0,1,1] ≤ Work [5,3,2]`) → `Work = [5,3,2] + [2,1,1] = [7,4,3]`
3. **`P4`** runs (`Need [4,3,1] ≤ Work [7,4,3]`) → `Work = [7,4,3] + [0,0,2] = [7,4,5]`
4. **`P2`** runs (`Need [6,0,0] ≤ Work [7,4,5]`) → `Work = [7,4,5] + [3,0,2] = [10,4,7]`
5. **`P0`** runs (`Need [7,4,3] ≤ Work [10,4,7]`) → `Work = [10,4,7] + [0,1,0] = [10,5,7]`

**Result:** Safe sequence **`⟨P1, P3, P4, P2, P0⟩`**. System is in a **Safe State**.

---

## 5. Exam Self-Check Quizzes

<details>
<summary><b>Q1: Why is <code>wait(mutex)</code> followed by <code>wait(empty)</code> a bug in Producer-Consumer?</b></summary>

If the buffer is full, the Producer holds `mutex` while sleeping on `empty`. The Consumer then tries to acquire `mutex` to drain the buffer—resulting in **immediate deadlock**.
</details>

<details>
<summary><b>Q2: Does an unsafe state always mean deadlock has already happened?</b></summary>

No. An **unsafe state** only means the OS cannot *guarantee* a deadlock-free execution sequence if all processes request their maximum declared resources.
</details>

<details>
<summary><b>Q3: When is a cycle in a Resource-Allocation Graph both necessary AND sufficient for deadlock?</b></summary>

When every resource type in the cycle has **exactly one instance**.
</details>

<details>
<summary><b>Q4: Compare Busy Waiting (Spinlock) vs Blocking Mutex.</b></summary>

**Spinlocks** loop checking a flag—great on multi-core CPUs when locks are held very briefly (avoids context-switch cost). **Blocking mutexes** put waiting threads to sleep—better on single-core CPUs or for longer critical sections.
</details>
