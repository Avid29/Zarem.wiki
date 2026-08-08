# RISC-V Versions & Extensions

### Base ISAs

TODO

### Extensions

TODO

# The RISC-V Register Set

RISC-V provides 32 general purpose-registers for standard profiles (or 16 registers for embedded `E` profiles). While all registers except x0 are architecturally identical, the RISC-V Application Binary Interface (ABI) defines standard usage conventions to ensure interoperability.

### The Zero Register
* The Zero Register (`zero` / `x0`): Hardwired to always hold the value `0`. Any write operations to `x0` are silently discarded. It is used to synthesize instructions, such as `nop`, `mv`, or `j`) and simplifies immediate comparisons and zeroing.

### Return Address
* Return Address (`ra`): Stores the return address when executing jump-and-link instructions (`jal`, `jalr`). It is caller-saved if the function makes nested calls.

### Pointer Registers
* Stack Pointer (`sp`): Points to the current top of the stack. By convention, the stack grows downwards (toward lower memory addresses), so a 16-byte allocation subtracts 16 from `sp`. Stack alignment must be maintained on 16-byte boundaries to ensure compatibility with SIMD extensions and 128-bit types like `long double` and `long long`.

* Global Pointer (`gp`): Points to the middle of a 4KiB region in the static data section, allowing efficient `gp`-relative relaxed addressing for global variables.

* Thread Pointer (`tp`): Points to the thread-local storage (TLS) data structure for the currently executing thread.

* Frame Pointer (`fp`): Points to the start of a function's stack frame.
<br/> NOTE: This double-functions as `s0` if frame pointers are disabled by the compiler.

### Temporary vs. Saved Registers
* Temporary Registers (`t0` - `t6`): These are caller-saved. Functions can overwrite these freely without preserving their values across calls.

* Saved Registers (`s0` - `s11`): These are callee-saved. If a function modifies any of these registers, it must save their original values to the stack and restore them before returning.
<br/> NOTE: `s0` double-functions as the frame pointer (`fp`) if frame pointers are enabled by the compiler.

### Argument and Result Register
* Argument Registers (`a0` - `a7`): Used to pass up to 8 arguments into functions, as well as return values. Any remaining argument are passed via the stack. In an `ecall` the `a7` register is used to pass the syscall number.