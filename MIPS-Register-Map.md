## Register Categories and Usage

MIPS provides 32 general-purpose registers. While they are physically identical (except for `$zero`), software conventions dictate how each should be used to ensure compatibility between different modules and functions.

#### The Zero Register
* The Zero Register (`$zero` / `$0`): Always holds the value `0`. Any attempt to write to this register is discarded. It is frequently used for clearing other registers or as a base for absolute addressing.

#### Function Arguments and Results
* Return **Values** (`$v0` and `$v1`): Used to return values from a function. `$v0` is also used to specify the service code for syscall operations.

* **Arguments** (`$a0` - `$a3`): Used to pass the first four arguments to a function. Additional arguments are typically passed via the stack.

#### Temporary vs. Saved Registers
* **Temporary** Registers (`$t0` - `$t9`): These are "caller-saved." A function can use these freely, but their values are not guaranteed to remain the same after calling another function (subroutine).

* **Saved** Registers (`$s0` - `$s7`): These are "callee-saved." If a function intends to use these registers, it must first save the original values (usually on the stack) and restore them before returning.

#### Special Purpose Registers

* **Assembler Temporary** (`$at`): Reserved for the assembler. This register may be overwritten by pseudo-instructions (like la or li) to handle large immediate values or address calculations. It should generally be avoided in manual coding.

* **Kernel** Registers (`$k0` and `$k1`): Reserved for use by the operating system or trap handler. These should not be used by user programs.

* **Return Address** (`$ra`): Stores the return address when an "and link" (`jal`, `bltzal`, etc) instruction is executed.

#### Pointer Registers

* **Global Pointer** (`$gp`): Points to the static data area for faster access to global variables.
* **Stack Pointer** (`$sp`): Points to the location on the top of the stack. The stack usually grows upwards (downwards in memory address), meaning a 4 byte **allocation** subtracts 4 from the stack pointer.
* **Frame Pointer** (`$fp`): Used to track the start of a function's stack frame. Often used as a stable reference when the stack pointer changes.

For more information on register usages, visit the [Calling Conventions](https://github.com/Avid29/Zarem/wiki/MIPS-Calling-Conventions) page.

## Register Encoding Table

| Encoding Table | 000     | 001   | 010   | 011   | 100   | 101   | 110   | 111   |
| -------------- | ------- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| 00             | `$zero` | `$at` | `$v0` | `$v1` | `$a0` | `$a1` | `$a2` | `$a3` |      
| 01             | `$t0`   | `$t1` | `$t2` | `$t3` | `$t4` | `$t5` | `$t6` | `$t7` |
| 10             | `$s0`   | `$s1` | `$s2` | `$s3` | `$s4` | `$s5` | `$s6` | `$s7` |
| 11             | `$t8`   | `$t9` | `$k0` | `$k1` | `$gp` | `$sp` | `$fp` | `$ra` |