# 💾 06 — I/O Systems, Mass Storage & File Systems

> [← Previous: Memory & Virtual Memory](../05-Memory-and-Virtual-Memory/README.md) | [Back to Hub](../README.md)

## 1. Disk Geometry & I/O Access Time Pipeline

```mermaid
flowchart LR
    R["I/O Request"] --> S["Seek Time<br/>(Move arm to cylinder)"]
    S --> ROT["Rotational Latency<br/>(Avg. = ½ full rotation)"]
    ROT --> TR["Transfer Time<br/>(Bytes / Transfer Rate)"]
    TR --> DONE["Data in RAM"]

    style DONE fill:#059669,stroke:#10b981,color:#ffffff
```

* **Disk Capacity Formula:** `Platters × Surfaces × Tracks × Sectors × Bytes/Sector`
* **Total Access Time:** `Seek Time + Rotational Latency + Transfer Time`

---

## 2. Disk Scheduling — Worked Queue (`0–199`, Head = `53`)

Request queue: **`98, 183, 37, 122, 14, 124, 65, 67`**

| Algorithm | Movement Order | Total Head Movement |
| :--- | :--- | :---: |
| **FCFS** | `53 → 98 → 183 → 37 → 122 → 14 → 124 → 65 → 67` | **`640`** cylinders |
| **SSTF** | `53 → 65 → 67 → 37 → 14 → 98 → 122 → 124 → 183` | **`236`** cylinders |
| **SCAN (left)** | `53 → 37 → 14 → 0 → 65 → 67 → 98 → 122 → 124 → 183` | **`208`** cylinders |
| **C-LOOK** | `53 → 65 → 67 → 98 → 122 → 124 → 183 → 14 → 37` | **`153`** cylinders |

---

## 3. RAID Levels Quick Reference

| Level | Technique | Redundancy | Best For |
| :---: | :--- | :---: | :--- |
| **RAID 0** | Striping | ❌ None | Max speed (scratch data) |
| **RAID 1** | Mirroring | ✅ 50% overhead | High reliability |
| **RAID 5** | Striping + Distributed Parity | ✅ 1-disk fault tolerance | Balanced cost/reliability |
| **RAID 6** | Striping + Dual Parity | ✅ 2-disk fault tolerance | Large enterprise arrays |

---

## 4. File Allocation Methods & UNIX Inode Diagram

```mermaid
flowchart LR
    subgraph C["Contiguous"]
        C1["Sequential blocks<br/>✅ Fast random access<br/>❌ External fragmentation"]
    end
    subgraph L["Linked / FAT"]
        L1["Pointer chain<br/>✅ No external frag<br/>❌ Slow random seek"]
    end
    subgraph I["Indexed / UNIX Inode"]
        I1["12 Direct pointers<br/>+ Single / Double / Triple Indirect<br/>✅ Best general-purpose"]
    end

    style I1 fill:#0f766e,stroke:#0d9488,color:#ffffff
```

---

## 5. Layered File System & Virtual File System (VFS)

```mermaid
flowchart TB
    APP["User Applications"] --> VFS["Virtual File System (VFS)<br/>Unified open() / read() / write() / close() API"]
    VFS --> LFS["Logical File System (Directories, Permissions, Inodes)"]
    LFS --> FOM["File-Organization Module (Logical → Physical Blocks)"]
    FOM --> BFS["Basic File System (Block Read/Write & Buffer Cache)"]
    BFS --> IOC["I/O Control (Device Drivers & Interrupt Handlers)"]
    IOC --> HW["Physical Storage (HDD • SSD • NFS Cloud)"]

    style VFS fill:#1d4ed8,stroke:#2563eb,color:#ffffff
    style HW fill:#334155,stroke:#475569,color:#ffffff
```

---

## 6. Exam Self-Check Quizzes

<details>
<summary><b>Q1: Why is mechanical disk scheduling unnecessary for SSDs?</b></summary>

SSDs are solid-state flash devices with **no spinning platters or moving read/write arms**, so seek time and rotational latency do not exist.
</details>

<details>
<summary><b>Q2: What is the difference between a Hard Link and a Symbolic (Soft) Link?</b></summary>

A **Hard Link** points directly to the same **inode** number (file persists until link count hits 0). A **Symbolic Link** is a small separate file storing a **path string** to the target (breaks if the target is moved or deleted).
</details>

<details>
<summary><b>Q3: Why does UNIX use Direct + Indirect pointers inside an Inode?</b></summary>

Small files are accessed instantly through **direct pointers** without extra disk reads, while huge files scale smoothly via **single, double, and triple indirect** pointer blocks.
</details>

<details>
<summary><b>Q4: What is the purpose of the Virtual File System (VFS) layer?</b></summary>

VFS abstracts away file-system differences so applications use identical system calls whether reading from local **ext4**, **NTFS**, **FAT32**, or a remote **NFS** share.
</details>
