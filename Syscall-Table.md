Currently Zarem only provides one collection of syscalls

| Name                 | Code ($v0) | Arguments    | Description |
| -------------------- | ---------- | ------------ | ----------- |
| Print Integer        | 1          | $a0: Int to print | Prints an integer. Does not add a newline. |
| Print Float          | 2          | $f12: Float to print | Prints a single-precision floating-point. Does not add a newline. |
| Print Double         | 3          | $f12: Double to print | Prints a double-precision floating-point. Does not add a newline. |
| Print String (ASCII) | 4          | $a0: Address of the string | Prints a null-terminated ascii string. Does not add a newline. |
| Read Integer         | 5          | None | Reads an integer from the console and stores it in $v0. Shuts down the emulation if input is invalid. |
| Read Float           | 6          | None | Reads a single-precision floating-point from the console and stores it in $f0. Shuts down the emulation if input is invalid. |
| Read Double          | 7          | None | Reads a double-precision from the console and stores it in $f0. Shuts down the emulation if input is invalid. |
| Read String (ASCII)  | 8          | $a0: Writeback Address. $a1: Max string size | Reads a null-terminated ascii string from the console and stores it in $v0. |
| Shut down            | 10         | None | Ends the emulation gracefully. |
| Print String (UTF16) | 80         | $a0: Address of the string | Prints a null-terminated utf16 string. Does not add a newline. |
| Read String (UTF16)  | 81         | $a0: Writeback Address. $a1: Max string size | Reads a null-terminated utf16 string from the console and stores it in $v0. |