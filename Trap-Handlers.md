NOTE: These docs will apply starting in 0.4.x. At time of writing, the current version is 0.3.60329 and these docs are not accurate.

# What is the "Trap Handler"

Zarem utilizes "Trap Handlers" to take care of syscalls, traps, execptions, etc when in hosted emulation. The trap handler can be changed by modifying the `TrapHost` value under the emulator config in a `.zrmp` project file. If you remove the `TrapHost` entirely, the emulator will run as a fully emulated machine, where traps and exceptions will jump to trap/exception vector.

# Built-in Trap Handlers

Zarem has a collection of provided trap handlers that can be selected from. This is primarily to retain backwards compatibility with other emulator systems. For new projects the Zarem Trap Handler is recommended.

## Zarem Trap Handler

To use the Zarem trap handler, set the `TrapHost` value to `Zarem`.

### Compatibility

This trap handler works with `MIPS` and `RISC-V`.

| Architecture | ID Register | Argument Registers | Result registers | Float Arg Register | Float Result Register |
| ------------ | ----------- | ------------------ | ---------------- | ------------------ | --------------------- |
| MIPS         | $v0         | $a0 - $a2          | $v0 - $v1        | $f12               | $f0                   |
| RISC-V       | a7          | a0 - a2            | a0 - a1          | f12                | f0                    |

### Syscall Table

| Operation     | Syscall ID | Arg 0 | Arg 1 | Arg 2 | Result 0 | Float Arg | Float Result |
| ------------- | ---------- | ----- | ----- | ----- | -------- | --------- | ------------ |
| Print Integer | 1          | The integer to print | 
| Read Integer  | 2          | | | | The read integer |
| Print String  | 3          | Address of null-terminated string to print | | Encoding* |
| Read String   | 4          | Address of input buffer | Buffer size | Encoding* |
| Print Float   | 5          | | | | | The single-precision floating-point value to print |
| Read Float    | 6          | | | | | | The read single-precision floating-point value|
| Print Double  | 7          | | | | | The double-precision floating-point value to print |
| Read Double   | 8          | | | | | | The read double-precision floating-point value|
| Shutdown      | 9          | 

\**Encoding: 0-ascii, 1-utf8, 2-utf16*

# Custom trap handler

Not currently supported. Plug-in system in the works.