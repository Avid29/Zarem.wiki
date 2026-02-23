Currently Zarem only provides one collection of syscalls

| Name          | Code ($v0) | Arguments    | Description |
| ------------- | ---------- | ------------ | ----------- |
| Print Integer | 1          | $a0: Int to print | Prints an integer. Does not add a newline. |
| Print String  | 4          | $a0: Address of the string | Prints a null-terminated string. Does not add a newline. |
| Read Integer  | 5          | None | Reads an integer from the console and stores it in $v0. Shuts down the emulation if input is invalid. |
| Read String   | 8          | $a0: Writeback Address. $a1: Max string size | Reads a string from the console and stores it in $v0 |
| Shut down     | 10         | None | Ends the emulation gracefully |