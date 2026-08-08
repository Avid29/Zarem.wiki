# Register Encoding Table

### Standard register encoding table

| Encoding Table | 000         | 001   | 010   | 011   | 100   | 101   | 110   | 111   |
| -------------- | ----------- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| 00             | `zero`      | `ra`  | `sp`  | `gp`  | `tp`  | `t0`  | `t1`  | `t2`  |      
| 01             | `s0` / `fp` | `s1`  | `a0`  | `a1`  | `a2`  | `a3`  | `a4`  | `a5`  |
| 10             | `a6`        | `a7`  | `s2`  | `s3`  | `s4`  | `s5`  | `s6`  | `s7`  |
| 11             | `s8`        | `s9`  | `s10` | `s11` | `t3`  | `t4`  | `t5`  | `t6`  |

\* *Note: In embedded (`E`) ISAs, only the top half of the table is usable.*

### 3-Bit Compressed Register Encoding

When the `C` (Compressed Instructions) extension is used, 16-bit instructions only have 3 bits to specify registers. These 3-bit encodings map directly to the most frequently used registers (`x8` - `x15` / row `01` above).

| 3-Bit Encoding | 000         | 001   | 010   | 011   | 100   | 101   | 110   | 111   |
| -------------- | ----------- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| ABI Name       | `s0` / `fp` | `s1`  | `a0`  | `a1`  | `a2`  | `a3`  | `a4`  | `a5`  |
| Register       | `x8`        | `x9`  | `x10` | `x11` | `x12` | `x13` | `x14` | `x15` |