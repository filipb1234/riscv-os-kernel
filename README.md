# RISC-V Multithreaded OS Kernel (OS1 course project)

A small multithreaded operating system kernel for a 64-bit RISC-V processor
(RV64IMA), written in C++ and RISC-V assembly, running in QEMU.
No standard library is used: everything is implemented from scratch.

> **Source code is private** until the course defense, due to the course's
> academic integrity rules. This page describes the design and my progress.

## Architecture
Layered interface, as required by the course specification:

    User program (tests)
    C++ API   – new/delete, Thread, Semaphore
    C API     – mem_alloc, mem_free, thread_create, ...
    ABI       – syscall number in a0, args in a1..a4, `ecall`
    ─────────────────────────── (user mode / supervisor mode)
    Kernel    – trap handler, memory allocator, scheduler, ...

## Progress
- [x] **Memory allocator** – first-fit allocation over a free list stored
      inside the heap, block splitting and coalescing of neighbours,
      64-byte block alignment, "magic number" headers that detect invalid
      and double frees
- [x] **Trap handling** – assembly entry routine (saves all registers),
      C++ handler dispatching on `scause` (system calls, timer and console
      interrupts), `sepc` adjustment and return with `sret`
- [x] **System calls end-to-end** – `mem_alloc` / `mem_free` through the
      ABI, C API and C++ API (`new`, `delete`, `new[]`, `delete[]`)
- [ ] Threads and context switching
- [ ] Semaphores
- [ ] Preemption (timer), sleeping, console I/O

## Some design decisions
- **Direct trap mode** (one entry point) instead of a vector table –
  all causes are dispatched in one place by `scause`.
- **One inline-asm statement per system call** with register-bound
  operands, so the compiler cannot clobber argument registers.
- **Trap handler gets a pointer to the saved register frame**, reading
  arguments from `regs[11..]` and writing the result to `regs[10]` (a0).
- **Allocator headers take a whole block**: simpler arithmetic and
  aligned pointers, at the cost of 64 B overhead per allocation.

## Tools
C++11, RISC-V GNU toolchain, QEMU, GDB (remote debugging), CLion, Make, Git.

