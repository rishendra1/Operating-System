# 🧠 05 — Memory Management & Virtual Memory

> [← Previous: Threads & Deadlocks](../04-Threads-Sync-and-Deadlocks/README.md) | [Back to Hub](../README.md) | [Next: I/O & File Systems →](../06-IO-and-File-Systems/README.md)

## 1. Address Translation & Hardware Protection (MMU)

```mermaid
flowchart LR
    CPU["CPU Logical Address"] --> C1{"addr ≥ Base?"}
    C1 -- "No" --> T["🚨 Trap: Addressing Error"]
    C1 -- "Yes" --> C2{"addr < Base + Limit?"}
    C2 -- "No" --> T
    C2 -- "Yes" --> RAM["✅ Physical RAM"]

    style T fill:#b91c1c,stroke:#dc2626,color:#ffffff
    style RAM fill:#059669,stroke:#10b981,color:#ffffff
```

### Dynamic Partition Allocation Strategies
| Strategy | Rule | Fragmentation & Speed |
| :--- | :--- | :--- |
| **First-Fit** | Allocate the **first** hole large enough | Fastest search |
| **Best-Fit** | Allocate the **smallest** hole large enough | Leaves tiny unusable slivers |
| **Worst-Fit** | Allocate the **largest** available hole | Leaves larger reusable holes |

---

## 2. Paging Hardware with TLB (Translation Lookaside Buffer)

Paging divides logical memory into fixed-size **pages** and physical RAM into same-size **frames**, eliminating **external fragmentation** (only small **internal fragmentation** remains in the last frame).

```mermaid
flowchart LR
    CPU["CPU: (Page p, Offset d)"] --> TLB{"TLB Associative Lookup"}
    TLB -- "Hit (α)" --> F["Frame f + Offset d"]
    TLB -- "Miss (1 - α)" --> PT["Page Table in RAM"]
    PT --> UPD["Load (p → f) into TLB"]
    PT --> F
    F --> RAM["Physical Memory (RAM)"]

    style F fill:#0f766e,stroke:#0d9488,color:#ffffff
```

### Worked Example: Effective Access Time (EAT)
$$EAT = \alpha(t + m) + (1 - \alpha)(t + 2m)$$
* Given **TLB lookup** $t = 20\text{ ns}$, **RAM access** $m = 100\text{ ns}$, **Hit ratio** $\alpha = 0.80$:
  $$EAT = 0.80(20 + 100) + 0.20(20 + 200) = 96 + 44 = \mathbf{140\text{ ns}}$$
* With **Hit ratio** $\alpha = 0.99$:
  $$EAT = 0.99(120) + 0.01(220) = 118.8 + 2.2 = \mathbf{121.0\text{ ns}}$$

---

## 3. Demand Paging & Page-Fault Handling Sequence

```mermaid
sequenceDiagram
    participant CPU
    participant PT as Page Table
    participant OS as OS Trap Handler
    participant Disk as Backing Store (Swap)
    participant RAM as Physical RAM

    CPU->>PT: Reference virtual page
    PT-->>OS: Valid-Invalid bit = 'i' → Page Fault Trap!
    OS->>Disk: Locate missing page on backing store
    Disk-->>RAM: Load page into a free frame
    OS->>PT: Update frame # & flip bit → 'v'
    OS-->>CPU: Restart faulting instruction
```

* **Copy-on-Write (CoW):** Used by `fork()` so parent and child initially share read-only physical frames. A private copy is allocated **only when one writes** to a page.

---

## 4. Page Replacement Algorithms & Worked Fault Counts

Reference string: `7, 0, 1, 2, 0, 3, 0, 4, 2, 3, 0, 3, 2, 1, 2, 0, 1, 7, 0, 1` (**3 Frames**)

| Algorithm | Eviction Policy | Page Faults | Belady's Anomaly? |
| :--- | :--- | :---: | :---: |
| **FIFO** | Oldest loaded page | **`15`** | ⚠️ **Yes** |
| **LRU** | Least recently used page | **`12`** | ✅ No (stack algorithm) |
| **Optimal (OPT)** | Furthest future use | **`9`** | ✅ No (theoretical lower bound) |

---

## 5. Exam Self-Check Quizzes

<details>
<summary><b>Q1: Differentiate between Internal and External Fragmentation.</b></summary>

* **Internal Fragmentation:** Unused bytes *inside* an allocated fixed block (happens in **paging**).
* **External Fragmentation:** Total free memory is enough, but scattered in non-contiguous holes too small for the request (happens in **contiguous allocation & segmentation**).
</details>

<details>
<summary><b>Q2: What is Belady's Anomaly?</b></summary>

In **FIFO** page replacement, giving a process **more frames** can counterintuitively cause **more page faults** (e.g., string `1,2,3,4,1,2,5,1,2,3,4,5` has 9 faults with 3 frames vs 10 faults with 4 frames).
</details>

<details>
<summary><b>Q3: What is Thrashing, and how do OSes stop it?</b></summary>

**Thrashing** happens when a system spends more time swapping pages to/from disk than executing instructions because active processes lack enough frames for their **Working Set**. Prevented via the **Working-Set Model** or **Page-Fault Frequency (PFF)** monitoring.
</details>

<details>
<summary><b>Q4: How does a 2-level page table save memory?</b></summary>

Instead of keeping one giant contiguous page table in RAM for unused virtual address regions, outer page table entries remain empty/null until inner sub-tables are actually needed.
</details>
