# 2. The processor and its addresses

Suppose an instruction reads a word from `DS:0120h`. Where will the board see the read? The answer depends first on the segment register `DS`, then on the processor's mode, then on an optional address translation. On a machine with a cache the board might see no read at all. We will follow the instruction one step at a time.

## The state of a running program

An 80386 has eight general registers, each 32 bits wide. Their names describe familiar uses, some enforced by individual instructions. A **word** here always means 16 bits. A **doubleword** or dword means 32 bits, regardless of bus width.

| Registers | Uses that matter at the hardware boundary |
|---|---|
| `EAX` | Arithmetic accumulator. Its low word `AX` and low byte `AL` carry word and byte port data. |
| `EDX` | High half of a wide product or dividend. `DX` holds a variable I/O port number. |
| `ECX` | Count, including repeated string transfers. `CL` supplies variable shift counts. |
| `EBX`, `EBP` | Base addresses. An address based on `EBP` normally uses the stack segment. |
| `ESI`, `EDI` | Source and destination indices for strings. |
| `ESP` | Stack pointer. A push decreases the active stack pointer before writing. |

The low words are `AX BX CX DX SP BP SI DI`. In the first four, bits 15–8 and 7–0 have separate names such as `AH` and `AL`. Writing `AL` preserves bits 31–8. In memory, a dword `12345678h` appears as `78 56 34 12` at increasing addresses. This **little-endian** order explains why the low half of an address register is often at the lower port. A device can still define a different transfer order for its own protocol.

The instruction pointer `EIP` supplies an offset in the code segment `CS`. Six segment registers select regions of memory. `SS` serves the stack, `DS` ordinary data, `ES` the destination of string moves, and `FS` and `GS` additional data. An instruction prefix can change the segment of many operands. A string move can choose a different source segment but still writes through `ES`.

`EFLAGS` records arithmetic results and controls execution. Carry describes unsigned overflow or borrow. Overflow describes signed range failure. Zero, sign and parity report properties of a result, and auxiliary carry records the carry across the low nibble. A branch must use a flag defined by the preceding operation. For example, `DIV` leaves the arithmetic flags undefined even if repeated trials on one chip always give the same answer.

Three flags affect the examples in this book. The direction flag `DF` makes string indices decrease when set. `CLD` clears it for forward copies. The interrupt flag `IF` admits ordinary external interrupts when set. The trap flag `TF` requests single stepping, so a handler can examine the state after an instruction. None of these flags freezes the peripheral clocks.

## Real mode and the first instruction

At reset the processor begins in **real mode**. In everyday real-mode addressing, loading a segment value establishes a base equal to that value shifted left four bits. The offset selects a byte relative to it. For example, `3000h:0120h` addresses `00030120h`. So does `3010h:0020h`. This overlap lets a 16-bit program move its 64 KiB view through memory.

A segment register has two parts. Software sees a 16-bit value. The CPU also keeps a hidden base, limit and access attributes. The hidden part explains a surprising first read.

| State at a 386 reset | Value |
|---|---|
| Visible `CS` | `F000h` |
| Hidden `CS` base | `FFFF0000h` |
| `EIP` | `0000FFF0h` |
| Sum | `FFFFFFF0h` |

On a DX the system ROM answers there. On an SX the available address lines present `FFFFF0h`, also sixteen bytes below the top of the physical space. A **far jump** loads both a code segment and a new offset. A real-mode far jump to `F000h:FFF0h` now uses the ordinary base `000F0000h` and reaches `000FFFF0h`. The numbers a program can see may be unchanged while the bus address changes. The Towns makes the last part of system ROM visible down there too.

Ordinary real-mode segments have a last valid byte at offset `FFFFh`. A 32-bit address prefix allows a large offset to be calculated. It does not by itself enlarge that limit. A word beginning at the last byte also needs the next byte. Check the end of the operand as well as its start.

## Protected mode

A program that wants a single continuous view of several megabytes can ask the processor to work in **protected mode**. In this mode a segment register holds a **selector**, which points to an eight-byte description of a region, called a **descriptor**. Loading the selector makes the CPU fetch and validate that description and keep it in the hidden part of the register.

A selector's upper 13 bits index an entry. Bit 2 chooses the global descriptor table (GDT) or the current local descriptor table (LDT). Bits 1–0 are the requested privilege level. `GDTR` contains the linear base and byte limit of the GDT. `LDTR` selects a descriptor that locates the LDT. GDT entry zero supplies the null selector convention. Loading a null selector into a data segment can mark it unused. An attempted data access through it then faults.

The descriptor says where the region starts, how far it extends, what type of access is legal and who can use it.

| Descriptor bits | Meaning for code and data |
|---|---|
| 15–0 and 51–48 | Low 16 and high four bits of the limit |
| 39–16 and 63–56 | Low 24 and high eight bits of the base |
| 43–40 | Type. Bit 43 distinguishes code from data. Other bits include readable code or writable data, conforming code or downward growth, and accessed. |
| 44 | One for code or data. Zero selects a system descriptor or gate. |
| 46–45, 47 | Descriptor privilege level and present flag |
| 52, 53 | Available to software and reserved on the 386, respectively |
| 54 | Default size in code, big-stack selection in a stack descriptor |
| 55 | Granularity. Zero counts bytes. One counts 4 KiB units and includes the whole final unit. |

With granularity one, a stored limit `000FFh` becomes `000FFFFFh`. The largest stored limit `FFFFFh` becomes `FFFFFFFFh`. A zero base and this maximum limit give a **flat segment**. Offsets and the resulting **linear addresses** are then numerically equal. In an expand-down data segment, valid offsets are *above* the limit, up to `FFFFh` or `FFFFFFFFh` according to the size bit. This permits a stack to grow toward a guard boundary.

The current privilege level (CPL) ranges from 0, the most privileged, to 3. For an ordinary data reference the larger numerical value of CPL and the selector's requested level must be no greater than the descriptor level. A writable stack segment requires all three levels to agree. Executable segments have their own rules. A normal direct call stays at the same privilege. A conforming code segment permits callers at numerically higher levels to run shared code at the caller's privilege. A controlled entry called a **call gate** names a target segment and offset and checks who may enter. A call to an inner level can switch to a trusted stack.

### Changing mode

Control register `CR0` contains the protection-enable bit `PE` at bit 0. A typical transition prepares a GDT and a suitable interrupt table, prevents ordinary interrupts during the transition, loads `GDTR` with `LGDT`, sets `PE` and makes a far jump to a code selector. It loads the data and stack selectors and a suitable stack pointer before allowing interrupts. All executing code and table data must remain reachable through the transition.

Why jump? Changing `PE` does not reload the hidden segment state. On a Marty 2, after a real-mode far jump and a change to `PE=1`, a read and even a write through a `CS` override can succeed before `CS` is reloaded. A proper protected-mode code descriptor would prohibit that write. Programs that switch back also have to establish suitable limits and sizes before returning to ordinary real-mode assumptions.

### Mixing sizes

A 32-bit code descriptor makes 32 bits the normal operand and address size. Prefix `66h` changes the operand size for one instruction. Prefix `67h` changes the address size. Both work in the opposite direction in 16-bit code. The stack segment's size bit independently chooses `SP` or `ESP` for implicit stack addressing.

For a concrete example, a 16-bit program can move dwords with `66h` followed by the string-move opcode `A5h`. With no address-size override it still uses `SI`, `DI` and, for repetition, `CX`. A transfer starting at `FFFEh` cannot fit its first dword in an ordinary 64 KiB segment. A transfer starting at `FFFCh` can fit, but the next 16-bit index wraps to zero. A larger operand is useful even on the SX, since it reduces instruction overhead per byte.

## Paging

Segmentation produces a linear address. With paging off, the processor uses that number as a physical address subject to its external bus width. With paging on, a second translation divides the linear space into 4 KiB **pages**. Each page can be placed at a different 4 KiB physical frame. This permits a continuous screen buffer in a program to reach a high device window, or adjacent program pages to occupy separated parts of RAM.

![The path from a segment and offset through a page directory and page table to a physical byte](https://raw.githubusercontent.com/wiki/drhelius/Geartowns/hardware-guide/figures/translation.svg)

*Figure 2.1. The lower twelve bits survive both page lookups. The addresses used to read the tables themselves are physical.*

Bit 31 of `CR0` is `PG`. On the 386, enable it only with protection enabled. `CR3` holds the physical base of a page directory aligned on a 4 KiB boundary. A directory contains 1,024 four-byte entries. Each present entry leads to a page table with another 1,024 four-byte entries.

Take linear address `00403124h`. Assume `CR3 = 00020000h`, a directory entry `00021003h` and a table entry `80001003h`.

1. Bits 31–22 give index 1. Read the directory entry at `00020004h`. Removing its low flag bits gives table base `00021000h`.
2. Bits 21–12 give index 3. Read the entry at `0002100Ch`. Its frame base is `80001000h`.
3. Add the page offset `124h`. The DX board sees `80001124h`, inside video RAM.

At both levels bits 0, 1 and 2 mean present, writable and accessible at user privilege. The example's low `03h` means present and writable for supervisor access. A user mapping needs permission at **both** levels. The CPU sets an accessed bit (5) for entries it uses and a dirty bit (6) for a written page in the final entry. On the 386 supervisor writes can bypass page read-only protection. The 486 adds `CR0.WP`, bit 16, to enforce it for supervisor writes too.

A cache of translations called the **translation lookaside buffer** (TLB) avoids repeating these two reads for every byte. Editing an entry in RAM can leave an earlier translation active. Reloading `CR3` invalidates the 386 translations. A 486 can invalidate the page containing a particular linear address with `INVLPG`. The translation cache is separate from the cache of actual instructions and data.

If a page is absent or access is denied, the CPU raises a **page fault**. `CR2` records the offending linear address. The error code distinguishes a missing page from a protection violation in bit 0, a write from a read in bit 1 and user from supervisor in bit 2. Save `CR2` early. A second fault can replace it. A handler can supply a page and retry a normal memory instruction. Device reads with side effects deserve special care. For instance, an input string instruction may have taken a byte from a port before its destination write faults. Arrange for destination pages to stay present.

A DMA controller sees neither segment selectors nor page tables. Giving it `00403124h` in the example would select a different location. A buffer spanning two linear pages may require two separate transfers even when the program can read it with a single string instruction.

## Interrupts, exceptions and tasks

A **vector** is an eight-bit number by which the CPU selects an entry routine. An external device can request service. An instruction such as `INT` can request a particular vector. A condition discovered by the CPU itself is an **exception**. All three can use the same table, so assigning the external vector numbers carefully matters.

In real mode the standard table begins at physical zero and contains 256 pairs of 16-bit words, offset first and segment second. Vector `40h` starts at `0100h`. On entry the CPU saves flags, code segment and return offset on the stack and clears `IF` and `TF`. An interrupt return (`IRET`) restores the saved state.

In protected mode the interrupt descriptor table (IDT) has eight-byte entries. `IDTR` gives its linear base and limit. An **interrupt gate** transfers to a handler and clears `IF`. A **trap gate** leaves `IF` unchanged. Each supplies a code selector and offset. A **task gate** selects a separate saved execution context. For a software `INT` the gate's privilege controls who can call it. An external request can enter a handler even when user code cannot call the same gate directly.

The **task state segment** (TSS) is a memory structure selected by the task register `TR`. It supplies stack pointers and selectors for entry to more privileged code. When the CPU moves inward through an ordinary interrupt gate it first selects the new stack, then saves the outer stack information as well as the return state. Some exceptions add an error code. Remove that code before `IRET`. General registers still need saving by the handler.

A full 386 hardware task switch goes further. It saves the old instruction pointer, flags, registers and segment selectors to the old TSS, loads the new context including `CR3` and checks the new selectors. A nested task can return through a backlink. The busy flag on a TSS descriptor prevents an illegal recursive entry. This explains why a bad task switch may fail after some state has already changed.

The TSS also locates an I/O permission bitmap. When the current privilege is insufficient for unrestricted I/O under the two-bit I/O privilege level in `EFLAGS`, a zero bitmap bit permits the corresponding port and a one denies it. A word operation needs both ports. **Virtual 8086 mode** (`EFLAGS.VM`) runs real-mode style segments inside protected execution at user privilege. Paging and I/O checks let a supervisor control which memory and peripherals that program can touch.

### When execution cannot continue normally

A fault generally identifies the instruction to retry. A trap generally reports a completed instruction. An abort may leave no useful point at which to resume.

| Vector | Condition | What to inspect first |
|---:|---|---|
| 0 | Division by zero or quotient too large | Dividend width, divisor and quotient range |
| 1, 3 | Debug event, breakpoint instruction | Debug status or the byte preceding the return address |
| 2 | Non-maskable interrupt (NMI) | Board-level source |
| 4, 5 | Overflow check, array bounds check | Overflow flag or bounds operand |
| 6, 7 | Invalid opcode, numeric device unavailable | CPU generation, instruction bytes or `CR0` |
| 8 | Double fault | Stack and tables needed to deliver the earlier exception |
| 9 | 386 coprocessor segment overrun | Numeric operand across a segment boundary |
| 10–13 | Invalid TSS, absent segment, stack fault, general protection | Error code, selectors, limits and privilege |
| 14 | Page fault | `CR2`, error code and both page entries |
| 16 | Numeric error | Floating-point state and earlier numeric operation |
| 17 | Alignment check on the 486 and later | User access with `CR0.AM` and `EFLAGS.AC` both set |

A second exception during delivery of the first can sometimes be handled in sequence. If delivery cannot proceed separately, the CPU may invoke vector 8 with an error code of zero. Failure to establish the emergency handler can put the processor in **shutdown**. The Towns board can respond with a reset. On a Marty 2, a missing stack page during delivery of a general-protection fault can reach the page-fault handler. A second page fault during page-fault delivery has produced shutdown even with a separate double-fault task available. Keep the handlers, descriptor tables and emergency stacks resident.

For finer observation the 386 has four linear breakpoint address registers `DR0` through `DR3`. `DR7` enables them and selects instruction execution, data writes or data reads and writes with a length. `DR6` identifies the conditions that fired. Instruction breakpoints act before execution. Data breakpoints ordinarily report after the access, by which time a status port or device window may have changed.

## Floating-point hardware

An optional 80387 adds the x87 numeric instruction set to suitable 386 machines. The CPU recognizes instruction bytes in the range `D8h` through `DFh`, calculates addresses and coordinates operand transfers. The numeric processor performs the calculation. It can still be working while integer instructions proceed. `WAIT`, also called `FWAIT`, gives software a synchronization point.

The numeric registers form an eight-entry stack. `ST(0)` names the current top and `ST(1)` the value below it. A three-bit top index rotates the names over physical registers. Each entry holds an extended value with a sign, a 15-bit exponent and a 64-bit significand including the integer bit. Two tag bits per register distinguish valid, zero, special and empty entries. Pushing onto a full stack or reading an empty one causes a stack fault within the numeric unit.

A useful sequence is `FLD` a 32-bit real, `FMUL` another memory operand, then `FSTP` a 32-bit result. The first converts to the internal format and pushes. The second replaces the top with a product. The third rounds to the destination format, stores and pops. Keeping the intermediate on the stack can give a different last bit from storing it and loading it again.

The control word masks invalid operation, denormal operand, division by zero, overflow, underflow and precision exceptions in bits 0–5. A set mask permits a defined default response. Status bits record the conditions. Bits 8–9 of the control word select 24, 53 or 64 significant bits for the basic arithmetic operations that honor precision control. Bits 10–11 select nearest with ties to even, down, up or toward zero. Initialization normally gives `037Fh`. An unmasked error can be reported at a later waiting instruction. The saved numeric instruction and operand addresses help locate its origin.

`CR0.EM` (bit 2) or `TS` (bit 3, task switched) can force a device-unavailable exception on numeric instructions. With `MP` (bit 1) set, `WAIT` also tests `TS`. This lets a supervisor defer saving numeric state until another task needs it. `ET` (bit 4) concerns the interface type. It cannot establish that a coprocessor is fitted.

A Marty 2 illustrates the danger. With `EM` and `TS` clear, `FNINIT` can return, a non-waiting status or control word store can produce `FFFFh`, and `WAIT` can finish. Yet `FLD1` can hang the machine. A normal unit after initialization has zero status. Treat failed presence checks as final. An arithmetic instruction is a poor presence test.

On a 486SX the ordinary processor has no working on-chip floating-point unit. A 487SX upgrade takes over the processor's work as well as providing floating point. A 486DX2 already includes the unit. On integrated designs `CR0.NE` selects native exception reporting at vector 16 when set, or external error signaling when clear. The Towns uses board IRQ13 for sound. A handler expecting a numeric error on that line would service the wrong hardware.

---

[← Inside the FM Towns](FM-Towns-Hardware-Guide-01) · [Guide contents](FM-Towns-Hardware-Guide) · [Memory, ROM and the bus →](FM-Towns-Hardware-Guide-03)
