# 📘 01 — Introduction to Operating Systems

> [← Back to Hub](../README.md) | [Next: Booting of a Computer System →](../02-Booting-of-Computer-System/README.md)

## 1. Computer System Architecture (Layered Block Diagram)

An **Operating System (OS)** acts as an intermediary between users/applications and computer hardware. It serves two fundamental goals:
1. **Resource Allocator:** Fairly and efficiently multiplexes CPU time, memory space, file storage, and I/O devices.
2. **Control Program:** Manages program execution to prevent errors and improper use of hardware.

```mermaid
flowchart TB
    subgraph Users["👤 Users & External Systems"]
        U1["User 1"]
        U2["User 2"]
        U3["User N"]
    end

    subgraph Apps["💻 System & Application Programs"]
        A1["Compiler (gcc)"]
        A2["Shell (bash / zsh)"]
        A3["Browser / IDE"]
        A4["Database Server"]
    end

    subgraph OSBox["⚙️ Operating System"]
        direction LR
        SC["System Call Interface"]
        K["Kernel (Process • Memory • File • I/O Mgr)"]
        DD["Device Drivers"]
        SC --- K --- DD
    end

    subgraph HWBox["🔧 Computer Hardware"]
        HW["CPU • Registers • Cache • RAM • Disk • Network • I/O"]
    end

    Users --> Apps --> OSBox --> HWBox

    style K fill:#0f766e,stroke:#0d9488,color:#ffffff
    style HW fill:#334155,stroke:#475569,color:#ffffff
```

| Layer | Definition | Resident in RAM? | Examples |
| :--- | :--- | :---: | :--- |
| **Kernel** | Core program running at all times | ✅ Always | Linux kernel, Windows NT kernel |
| **System Programs** | Utilities shipped with OS, outside kernel | ❌ On demand | `gcc`, `bash`, `ls`, editors |
| **Application Programs** | Software solving user tasks | ❌ On demand | Chrome, VS Code, games |

---

## 2. Dual-Mode Operation & System Call Flow

Modern CPUs enforce hardware protection via a **mode bit**: `1` = **User Mode**, `0` = **Kernel (Privileged) Mode**.

```mermaid
flowchart LR
    UM["User Process<br/><b>Mode Bit = 1</b><br/>(Restricted Access)"] -- "1. Syscall / Trap / Interrupt<br/>(Hardware sets bit → 0)" --> KM["OS Kernel<br/><b>Mode Bit = 0</b><br/>(Full Hardware Access)"]
    KM -- "2. Execute Privileged Service<br/>(Validate args, perform I/O)" --> KM
    KM -- "3. Return from Trap<br/>(Hardware restores bit → 1)" --> UM

    style UM fill:#1d4ed8,stroke:#2563eb,color:#ffffff
    style KM fill:#b91c1c,stroke:#dc2626,color:#ffffff
```

### Three Ways to Pass Parameters to a System Call
1. **Registers:** Fastest, but limited by CPU register count.
2. **Block / Table in Memory:** Parameters placed in a memory block; only the block's address is passed in a register (used by **Linux** and **Solaris**).
3. **Stack:** Pushed onto the stack by the program and popped off by the OS.

### Six Categories of System Calls
| Category | Purpose | UNIX / POSIX Examples | Windows Examples |
| :--- | :--- | :--- | :--- |
| **Process Control** | Create, terminate, wait | `fork()`, `exec()`, `exit()`, `wait()` | `CreateProcess()`, `ExitProcess()` |
| **File Management** | Create, read, write files | `open()`, `read()`, `write()`, `close()` | `CreateFile()`, `ReadFile()` |
| **Device Management** | Request/release devices | `ioctl()`, `read()`, `write()` | `SetConsoleMode()`, `ReadConsole()` |
| **Information Maintenance** | Time, PID, attributes | `getpid()`, `alarm()`, `sleep()` | `GetCurrentProcessID()`, `Sleep()` |
| **Communications** | IPC between processes | `pipe()`, `shmget()`, `mmap()` | `CreatePipe()`, `MapViewOfFile()` |
| **Protection** | Permissions & ownership | `chmod()`, `umask()`, `chown()` | `SetFileSecurity()` |

---

## 3. Operating System Services

```mermaid
mindmap
  root((OS Services))
    User Convenience
      User Interface (CLI / GUI / Batch)
      Program Execution
      I/O Operations
      File-System Manipulation
      Communications (Shared Memory / Message Passing)
      Error Detection
    System Efficiency
      Resource Allocation
      Accounting
      Protection & Security
```

---

## 4. Instruction Cycle & Interrupt Handling (IVT / ISR)

```mermaid
sequenceDiagram
    participant CPU
    participant Mem as Main Memory
    participant Dev as I/O Controller
    participant IVT as Interrupt Vector Table

    loop Fetch–Decode–Execute–Interrupt
        CPU->>Mem: Fetch instruction (PC → IR, PC++)
        CPU->>CPU: Decode & Execute instruction
        Dev-->>CPU: Raise Hardware Interrupt (I/O Complete)
        CPU->>IVT: Lookup Interrupt # → get ISR address
        IVT-->>CPU: Save current PC & status register on stack
        CPU->>CPU: Execute Interrupt Service Routine (ISR)
        CPU->>CPU: Restore saved state & resume interrupted program
    end
```

### Three I/O Techniques Compared
```mermaid
flowchart LR
    subgraph PIO["1. Programmed I/O (Polling)"]
        P1["CPU polls device status bit<br/>in tight loop<br/>❌ Wastes CPU (busy-wait)"]
    end
    subgraph IDIO["2. Interrupt-Driven I/O"]
        I1["Device interrupts CPU<br/>after every word/byte<br/>⚠️ High overhead for bulk I/O"]
    end
    subgraph DMA["3. Direct Memory Access (DMA)"]
        D1["DMA moves entire block<br/>Device ↔ RAM directly<br/>✅ 1 interrupt per block"]
    end

    PIO ~~~ IDIO ~~~ DMA
    style D1 fill:#059669,stroke:#10b981,color:#ffffff
```

---

## 5. Evolution of Operating Systems

```mermaid
timeline
    title Evolution of Operating Systems
    1950s : Bare Machine : Punched cards, console switches, idle CPU during I/O
    1956  : Simple Batch : GM-NAA I/O, resident monitor, automatic job sequencing, spooling
    1960s : Multiprogramming & Time-Sharing : IBM OS/360, overlaps I/O & CPU, timer quantum
    1970s : UNIX Era : Written in C, portable, standard POSIX system call interface
    1980s–Present : Modern OS : Windows, Linux, macOS, Android, iOS, Cloud & Real-Time
```

---

## 6. Kernel Architectures Compared

```mermaid
flowchart TB
    subgraph Mono["Monolithic (Traditional UNIX / Linux Core)"]
        M1["All OS services in single kernel space<br/>✅ Very fast direct calls<br/>❌ Single bug can crash entire OS"]
    end
    subgraph Layer["Layered (THE System)"]
        L0["Layer 0: Hardware"] --> L1["Layers 1..N-1: OS Services"] --> LN["Layer N: User Interface"]
    end
    subgraph Micro["Microkernel (Mach, QNX, Minix)"]
        MK["Minimal Kernel:<br/>IPC • Memory • Scheduling"] <--> US["User Space Servers:<br/>File System • Device Drivers"]
    end
    subgraph LKM["Loadable Kernel Modules (Modern Linux / Solaris)"]
        LK["Core Kernel"] <--> MOD["Dynamic Modules (.ko)<br/>Loaded on demand without reboot"]
    end
```

| Architecture | Performance | Stability / Isolation | Extensibility |
| :--- | :---: | :---: | :---: |
| **Monolithic** | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐ |
| **Layered** | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| **Microkernel** | ⭐⭐⭐ (IPC overhead) | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **LKM / Hybrid** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |

---

## 7. Exam Self-Check Quizzes

<details>
<summary><b>Q1: Differentiate between a hardware interrupt and a trap (software interrupt).</b></summary>

A **hardware interrupt** is generated **asynchronously** by an external device controller (e.g., disk completion, keyboard press). A **trap** is generated **synchronously** by an executing instruction requesting a system call or causing an error (e.g., divide-by-zero, invalid memory access).
</details>

<details>
<summary><b>Q2: Why is DMA crucial for high-speed storage and network interfaces?</b></summary>

Without DMA, the CPU must handle an interrupt and copy every single byte/word. DMA offloads bulk block transfers directly between the controller and RAM, generating only **one interrupt per block**.
</details>

<details>
<summary><b>Q3: Why can't user programs directly execute <code>CLI</code> (disable interrupts) or <code>HALT</code>?</b></summary>

Those are **privileged instructions** allowed only in **Kernel Mode (`mode bit = 0`)**. Allowing them in User Mode would let a buggy or malicious program freeze the entire system.
</details>

<details>
<summary><b>Q4: Why does a Microkernel offer better fault isolation than a Monolithic kernel?</b></summary>

File systems, networking, and drivers run as isolated **user-space servers**. If a driver crashes, it does not corrupt kernel memory or panic the entire operating system.
</details>
