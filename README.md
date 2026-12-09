```text
                   -`                    wersanil@cachyos
                  .o+`                   ----------------
                 `ooo/                   OS: CachyOS Linux x86_64
                `+oooo:                  Role: Systems & Backend Engineer
               `+oooooo:                 Kernel Dev: NovaX (#![no_std] Rust)
               -+oooooo+:                Shell: fish + starship
             `/:-:++oooo+:               Editor: VS Codium
            `/++++/+++++++:              Focus: Bare-metal, Concurrency, APIs
           `/++++++++++++++:             AI Agent: OpenCode
          `/+++ooooooooooooo/`
         ./ooosssso++osssssso+`
        .oossssso-````/ossssss+`
       -osssssso.      :ssssssso.
      :osssssss/        osssso+++.
     /ossssssss/        +ssssooo/-
   `/ossssso+/:-        -:/+osssso+-
  `+sso+:-`                 `.-/+oso:
 `++:.                           `-/+/
 .`                                 `/
```

<div align="center">

**Building bare-metal kernels and high-throughput backends from scratch.**

</div>


---

### `0x01` · Featured Engineering — [NovaX OS](https://github.com/wersanil/NovaX)

> **Multicore capability-based microkernel OS written from scratch in pure `#![no_std]` Rust for `x86_64`** *(Part of FreeMind Soft)*

| Subsystem | Implementation Details |
| :--- | :--- |
| **Architecture** | Microkernel with strict isolation & capability-based access control |
| **Execution** | Bare-metal `x86_64`, zero standard library (`#![no_std]`), custom allocator |
| **Concurrency** | Symmetric Multiprocessing (SMP), APIC interrupts, lock-free primitives |
| **IPC & Drivers** | Fast message-passing IPC, user-space driver model, custom network stack |

---

### `0x02` · Backend & Systems Matrix

* **Systems Programming:** Memory-safe low-level code in **Rust** & **C**, inline `x86_64` assembly, ELF loaders, and hardware abstraction layers.
* **Backend Architecture:** Asynchronous REST/gRPC APIs, microservice communication, WebSockets, and high-concurrency event loops.
* **Data & Storage:** Relational database design (**PostgreSQL**, **SQLite**), caching layers (**Redis**), and binary serialization protocols.
* **Infrastructure & DevOps:** Containerization (**Docker**), CI/CD pipelines, Linux server hardening, and bare-metal emulation (**QEMU / KVM**).

---

### `0x03` · Tech Stack

<div align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=rust,py,go,linux,arch,docker,postgres,redis,git,bash&theme=dark" alt="Tech Stack" />
  </a>
</div>

---

<details>
<summary><b><code>$ cat ~/.config/environment.toml</code> — Dev Environment & Tooling (Click to expand)</b></summary>
<br>

```toml
[system]
distro = "CachyOS (x86-64-v3/v4 optimized)"
kernel = "linux-cachyos (BORE scheduler)"
filesystem = "Btrfs"

[toolchain]
compilers = ["rustc (nightly)", "clang / llvm", "gcc", "nasm"]
debugging = ["gdb", "qemu-system-x86_64", "wireshark", "perf"]
containers = ["docker", "podman"]

[philosophy]
motto = "Understand the hardware, own the stack, zero magic."
```

</details>

---

<div align="center">

**[GitHub](https://github.com/wersanil)** · **[NovaX Repository](https://github.com/wersanil/NovaX)**

</div>
