# ⚡ 02 — Booting of a Computer System

> [← Previous: Introduction to OS](../01-Introduction-to-OS/README.md) | [Back to Hub](../README.md) | [Next: Process Scheduling →](../03-Process-Scheduling/README.md)

## 1. End-to-End Booting Flowchart

**Booting** is the process of loading the operating system kernel into main memory (RAM) and initializing the system so it is ready for user interaction.

* **Cold Boot:** Powering on from a completely turned-off state (full POST runs).
* **Warm Boot (Soft Reset):** Restarting via OS/Ctrl+Alt+Del without cutting power (partial hardware check).

```mermaid
flowchart TD
    A["🔌 Power On / System Reset"] --> B["CPU jumps to ROM Reset Vector<br/>(Bootstrap Loader / BIOS or UEFI)"]
    B --> C["🧪 POST (Power-On Self Test)<br/>Verifies CPU, RAM, Bus, Keyboard, Video"]
    C --> D{"Hardware OK?"}
    D -- "No" --> E["🚨 POST Beep Codes / Halt"]
    D -- "Yes" --> F["🔍 Scan Boot Order<br/>(NVMe/SSD/HDD → USB → Optical → PXE Network)"]
    F --> G["Load MBR (Sector 0, 512 bytes)<br/>to RAM (e.g., 0x7C00H)"]
    G --> H["Check Signature (0x55AA) &<br/>Locate Active Partition"]
    H --> I["Load Secondary Boot Loader<br/>(GRUB2 / LILO / Windows Bootmgr)"]
    I --> J["Dual-Boot Menu<br/>(User selects OS)"]
    J --> K["Load & Decompress OS Kernel<br/>(Privileged / Kernel Mode)"]
    K --> L["Initialize Drivers, Mount Root FS,<br/>Start init / systemd (PID 1)"]
    L --> M["✅ Launch Login / Display Manager<br/>→ Drop to User Mode Shell"]

    style A fill:#1d4ed8,stroke:#2563eb,color:#ffffff
    style M fill:#059669,stroke:#10b981,color:#ffffff
    style E fill:#b91c1c,stroke:#dc2626,color:#ffffff
```

---

## 2. Boot Sequence Diagram (Hardware → Firmware → Kernel → User)

```mermaid
sequenceDiagram
    participant CPU
    participant FW as BIOS / UEFI (ROM)
    participant Disk as MBR / ESP Partition
    participant BL as GRUB / Bootmgr
    participant Kernel as OS Kernel
    participant Init as init / systemd (PID 1)
    participant User as User Shell

    CPU->>FW: Reset vector loads firmware entry point
    FW->>FW: Execute POST & initialize chipset/RAM
    FW->>Disk: Read Sector 0 (MBR 512B) or EFI Boot file
    Disk->>BL: Transfer control to secondary boot loader
    BL->>Kernel: Load kernel image & initramfs into RAM
    Kernel->>Kernel: Setup page tables, interrupts, drivers & mount /
    Kernel->>Init: Spawn first user-space process (PID 1)
    Init->>User: Start login → authenticate → drop privileges
```

---

## 3. Master Boot Record (MBR) 512-Byte Block Diagram

```mermaid
flowchart LR
    subgraph MBR["Master Boot Record (MBR) — Sector 0 — Total: 512 Bytes"]
        B1["Bootstrap Code<br/><b>446 Bytes</b><br/>(Scans partition table)"]
        B2["Partition Table<br/><b>64 Bytes</b><br/>(4 × 16-byte entries)"]
        B3["Boot Signature<br/><b>2 Bytes</b><br/>(0x55AA)"]
    end

    B1 --> B2 --> B3

    style B1 fill:#0f766e,stroke:#0d9488,color:#ffffff
    style B2 fill:#1d4ed8,stroke:#2563eb,color:#ffffff
    style B3 fill:#b45309,stroke:#d97706,color:#ffffff
```

---

## 4. Dual-Boot Partition Map (GRUB Example)

```mermaid
flowchart LR
    subgraph Drive["Physical SSD / HDD"]
        P0["MBR / ESP<br/>(GRUB2 Installed)"]
        P1["Partition 1 (NTFS)<br/>Windows OS"]
        P2["Partition 2 (ext4)<br/>Linux OS (/)"]
        P3["Partition 3 (swap)<br/>Linux Swap Space"]
    end

    P0 -- "Menu Option 1" --> P1
    P0 -- "Menu Option 2" --> P2
    P2 --- P3
```

---

## 5. Legacy BIOS (MBR) vs. Modern UEFI (GPT)

| Feature | Legacy BIOS + MBR | Modern UEFI + GPT |
| :--- | :--- | :--- |
| **Max Disk Capacity** | ~2.2 TB (32-bit LBA) | > 9 ZB (64-bit LBA) |
| **Max Primary Partitions** | 4 (or 3 + Extended) | 128+ (Windows default) |
| **CPU Mode** | 16-bit Real Mode | 32-bit or 64-bit Protected Mode |
| **Boot Security** | None | **Secure Boot** (signed bootloaders) |
| **UI** | Text-only keyboard | Mouse-friendly GUI & network boot |

---

## 6. Exam Self-Check Quizzes

<details>
<summary><b>Q1: Why is the initial bootstrap loader stored in ROM/flash instead of RAM?</b></summary>

RAM is volatile and empty when power is turned on. Storing BIOS/UEFI in non-volatile firmware guarantees the CPU always finds valid startup instructions at the reset vector.
</details>

<details>
<summary><b>Q2: What happens if bytes 510–511 of Sector 0 are NOT <code>0x55AA</code>?</b></summary>

The BIOS treats the disk as non-bootable and moves on to the next device in the boot order (or displays `"No bootable device found"`).
</details>

<details>
<summary><b>Q3: Why is a two-stage boot loader (MBR → GRUB) used instead of putting the whole OS loader inside MBR?</b></summary>

The MBR only has **446 bytes** for bootstrap code—far too small to parse file systems (ext4, NTFS), display dual-boot menus, or decompress a modern kernel image.
</details>

<details>
<summary><b>Q4: What is PID 1 in Linux/UNIX?</b></summary>

**`init`** (traditional) or **`systemd`** (modern Linux). It is the very first user-space process launched by the kernel and is responsible for starting all system services, login prompts, and adopting orphan processes.
</details>
