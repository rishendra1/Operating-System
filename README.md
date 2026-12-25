# 🖥️ Operating Systems — Interactive Deep-Dive Hub (v4)

![Course](https://img.shields.io/badge/Subject-Operating%20Systems-0f766e?style=for-the-badge)
![Format](https://img.shields.io/badge/Format-100%25%20Markdown%20%2B%20Mermaid-7c3aed?style=for-the-badge)
![Modules](https://img.shields.io/badge/Modules-6%20Deep--Dive%20Guides-1d4ed8?style=for-the-badge)
![Diagrams](https://img.shields.io/badge/Diagrams-100%25%20GitHub%20Native-059669?style=for-the-badge)

> [!TIP]
> **v4 Deep-Dive Edition:** Every module has been substantially expanded with **multi-layer block diagrams**, **step-by-step worked numerical traces**, **C/POSIX pseudocode & system calls**, **comprehensive comparison tables**, **exam trap notes**, and **collapsible `<details>` self-check quizzes**. All diagrams use standard Mermaid syntax (`flowchart`, `sequenceDiagram`, `stateDiagram-v2`, `gantt`, `mindmap`, `timeline`) guaranteed to render natively on GitHub, VS Code, and Obsidian.

---

## 🗺️ Interactive Course Map

```mermaid
flowchart LR
    U1["📘 01: Introduction to OS<br/>Architecture • Dual-Mode • Syscalls • DMA • Kernels"]
    U2["⚡ 02: Booting of a Computer<br/>BIOS/UEFI • POST • MBR/GPT • GRUB • Init/Systemd"]
    U3["⚙️ 03: Process Scheduling<br/>PCB • 7-State • fork/exec • FCFS/SJF/SRTF/RR • IPC"]
    U4["🧵 04: Threads, Sync & Deadlocks<br/>Pthreads • Mutex/Semaphores • Monitors • Banker's"]
    U5["🧠 05: Memory & Virtual Memory<br/>MMU • Segmentation • Paging/TLB • CoW • Thrashing"]
    U6["💾 06: I/O & File Systems<br/>DMA • RAID • Disk Scheduling • Inodes • VFS"]

    U1 --> U2 --> U3 --> U4 --> U5 --> U6

    click U1 "./01-Introduction-to-OS/README.md" "Open 01: Introduction to OS"
    click U2 "./02-Booting-of-Computer-System/README.md" "Open 02: Booting Guide"
    click U3 "./03-Process-Scheduling/README.md" "Open 03: Process Scheduling"
    click U4 "./04-Threads-Sync-and-Deadlocks/README.md" "Open 04: Threads, Sync & Deadlocks"
    click U5 "./05-Memory-and-Virtual-Memory/README.md" "Open 05: Memory & Virtual Memory"
    click U6 "./06-IO-and-File-Systems/README.md" "Open 06: I/O & File Systems"

    style U1 fill:#0f766e,stroke:#0d9488,color:#ffffff
    style U2 fill:#b45309,stroke:#d97706,color:#ffffff
    style U3 fill:#1d4ed8,stroke:#2563eb,color:#ffffff
    style U4 fill:#6d28d9,stroke:#7c3aed,color:#ffffff
    style U5 fill:#be185d,stroke:#db2777,color:#ffffff
    style U6 fill:#334155,stroke:#475569,color:#ffffff
```

---

## 📚 Module Directory

| # | Module File | Block Diagrams & Visuals | Depth Highlights |
| :---: | :--- | :--- | :--- |
| **01** | [01-Introduction-to-OS/README.md](./01-Introduction-to-OS/README.md) | 7 diagrams (Layered OS, Dual-Mode, Syscall Interface, IVT/ISR, PIO vs Interrupt vs DMA, Timeline, 4 Kernel Architectures) | 6 Syscall categories, storage hierarchy, kernel traps, 4 exam quizzes |
| **02** | [02-Booting-of-Computer-System/README.md](./02-Booting-of-Computer-System/README.md) | 5 diagrams (Full Boot Flowchart, Hardware→User Sequence, 512B MBR Block, Dual-Boot Partition Map, Legacy vs UEFI Flow) | Cold vs Warm boot, BIOS vs UEFI table, GRUB/NTLDR/init/systemd, 4 quizzes |
| **03** | [03-Process-Scheduling/README.md](./03-Process-Scheduling/README.md) | 8 diagrams (Memory+PCB, 7-State, Scheduling Queues, `fork()` Tree, Context Switch, 3 Gantt Charts, IPC) | Full WT/TAT/RT math for FCFS/SJF/SRTF/Priority/RR/HRRN, Multilevel Feedback Queue, 5 quizzes |
| **04** | [04-Threads-Sync-and-Deadlocks/README.md](./04-Threads-Sync-and-Deadlocks/README.md) | 6 diagrams (Process vs Thread, 3 MT Models, Critical Section, Producer-Consumer, RAG, Banker's Flow) | Peterson's & hardware atomics, Semaphore/Monitor pseudocode, full 5-process Banker's trace, 5 quizzes |
| **05** | [05-Memory-and-Virtual-Memory/README.md](./05-Memory-and-Virtual-Memory/README.md) | 6 diagrams (Base/Limit MMU, Dynamic Partitioning, Segmentation, Paging+TLB, Page-Fault Sequence, CoW & Thrashing) | First/Best/Worst Fit, multi-level paging, worked EAT & FIFO/LRU/OPT frame traces, 5 quizzes |
| **06** | [06-IO-and-File-Systems/README.md](./06-IO-and-File-Systems/README.md) | 6 diagrams (Disk Geometry, I/O Pipeline, Directory Trees, Allocation Methods, UNIX Inode Block Map, VFS Stack) | Full FCFS/SSTF/SCAN/C-SCAN/C-LOOK head math, RAID 0/1/5/6, hard vs soft links, 5 quizzes |

---

<details>
<summary><b>🎯 Expand: Master Exam Revision Checklist</b></summary>

- [ ] **01 — Intro:** Dual-mode bit (`0`/`1`), system call parameter passing, IVT/ISR interrupt handling, DMA vs PIO, Monolithic vs Microkernel vs Hybrid vs LKM
- [ ] **02 — Booting:** Reset vector → POST → MBR (`446B + 64B + 2B`) / GPT → GRUB → Kernel decompression → `init`/`systemd` → User shell
- [ ] **03 — Scheduling:** PCB contents, 7-state transitions, zombie vs orphan, preemptive vs non-preemptive Gantt charts & WT/TAT/RT calculations, MLFQ
- [ ] **04 — Sync & Deadlocks:** Amdahl's Law, Peterson's solution, `mutex` vs `semaphore` vs `monitor`, 4 Coffman conditions, RAG cycle rule, Banker's safety + resource-request algorithm
- [ ] **05 — Memory:** Internal vs external fragmentation, dynamic partitioning, segmentation vs paging, TLB EAT, 2-level page table math, demand paging, FIFO/LRU/Optimal & Belady's anomaly
- [ ] **06 — I/O & Files:** Disk access time (`Seek + Rotational + Transfer`), FCFS/SSTF/SCAN/C-SCAN/LOOK/C-LOOK, RAID levels, Contiguous/Linked/Indexed/Inode pointers, VFS layer

</details>

**Primary Reference:** Silberschatz, Galvin, and Gagne — *Operating System Concepts (9th Edition)*
