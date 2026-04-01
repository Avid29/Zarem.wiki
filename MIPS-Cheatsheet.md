# Register Encoding Table

| Encoding Table | 000     | 001   | 010   | 011   | 100   | 101   | 110   | 111   |
| -------------- | ------- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| 00             | `$zero` | `$at` | `$v0` | `$v1` | `$a0` | `$a1` | `$a2` | `$a3` |      
| 01             | `$t0`   | `$t1` | `$t2` | `$t3` | `$t4` | `$t5` | `$t6` | `$t7` |
| 10             | `$s0`   | `$s1` | `$s2` | `$s3` | `$s4` | `$s5` | `$s6` | `$s7` |
| 11             | `$t8`   | `$t9` | `$k0` | `$k1` | `$gp` | `$sp` | `$fp` | `$ra` |

# MIPS Instruction List

### Real Instructions

| Instruction Name | Arg Pattern    | Version Added | Version Removed | Assembler Support | Emulator Support |
| ----------- | ------------------- | --------------| --------------- | ----------------- | ---------------- |
| abs.fmt     | $fd, $fs, $ft       | MIPS I        |                 | Yes ✅            | Yes ✅          |
| add         | $rd, $rs, $rt       | MIPS I        |                 | Yes ✅            | Yes ✅          |
| addi        | $rd, $rs, immediate | MIPS I        |                 | Yes ✅            | Yes ✅          |
| addiu       | $rd, $rs, immediate | MIPS I        |                 | Yes ✅            | Yes ✅          |
| addu        | $rd, $rs, $rt       | MIPS I        |                 | Yes ✅            | Yes ✅          |
| addupc      | $rs, immediate      | MIPS R6       |                 | No ❌             | No ❌           | 
| add.fmt     | $fd, $fs, $ft       | MIPS I        |                 | Yes ✅            | Yes ✅          |
| and         | $rd, $rs, $rt       | MIPS I        |                 | Yes ✅            | Yes ✅          |
| andi        | $rd, $rs, immediate | MIPS I        |                 | Yes ✅            | Yes ✅          |
| beq         | $rs, $rt, offset    | MIPS I        |                 | Yes ✅            | Yes ✅          |
| bgez        | $rs, offset         | MIPS I        |                 | Yes ✅            | Yes ✅          |
| bgezall     | $rs, offset         | MIPS II       | MIPS R6         | Yes ✅            | Yes ✅          |
| bgezl       | $rs, offset         | MIPS II       | MIPS R6         | Yes ✅            | Yes ✅          |
| bgtz        | $rs, offset         | MIPS I        |                 | Yes ✅            | Yes ✅          |
| bitswap     | $rd, $rt            | MIPS R6       |                 | No ❌             | No ❌           | 
| blez        | $rs, offset         | MIPS I        |                 | Yes ✅            | Yes ✅          |
| bltz        | $rs, offset         | MIPS I        |                 | Yes ✅            | Yes ✅          |
| bltzall     | $rs, offset         | MIPS II       | MIPS R6         | Yes ✅            | Yes ✅          |
| bltzl       | $rs, offset         | MIPS II       | MIPS R6         | Yes ✅            | Yes ✅          |
| bne         | $rs, $rt, offset    | MIPS I        |                 | Yes ✅            | Yes ✅          |
| break       | none                | MIPS I        |                 | Yes ✅            | Yes ✅          |
| ceil.L.fmt  | $fd, $fs            | MIPS III      |                 | Yes ✅            | Yes ✅          |
| ceil.W.fmt  | $fd, $fs            | MIPS I        |                 | Yes ✅            | Yes ✅          |
| clo         | $rd, $rs            | MIPS R1       | MIPS R6         | Yes ✅            | Yes ✅          |
| clz         | $rd, $rs            | MIPS R1       | MIPS R6         | Yes ✅            | Yes ✅          |
| cvt.D.fmt   | $fd, $fs            | MIPS I        |                 | Yes ✅            | Yes ✅          |
| cvt.L.fmt   | $fd, $fs            | MIPS III      |                 | Yes ✅            | Yes ✅          |
| cvt.S.fmt   | $fd, $fs            | MIPS I        |                 | Yes ✅            | Yes ✅          |
| cvt.W.fmt   | $fd, $fs            | MIPS I        |                 | Yes ✅            | Yes ✅          |
| deret       | none                | MIPS R1       |                 | Yes ✅            | Yes ✅          |
| di          | none                | MIPS R2       |                 | Yes ✅            | Yes ✅          |
| di          | $rt                 | MIPS I        |                 | Yes ✅            | Yes ✅          |
| div         | $rs, $rt            | MIPS I        |                 | Yes ✅            | Yes ✅          | 
| divu        | $rs, $rt            | MIPS I        |                 | Yes ✅            | Yes ✅          |
| div.fmt     | $fd, $fs, $ft       | MIPS I        |                 | Yes ✅            | Yes ✅          | 
| ei          | none                | MIPS I        |                 | Yes ✅            | Yes ✅          |
| ei          | $rt                 | MIPS I        |                 | Yes ✅            | Yes ✅          |
| eret        | none                | MIPS I        |                 | Yes ✅            | Yes ✅          |
| ext         | $rt, $rs, size, pos | MIPS R2       |                 | Yes ✅            | Yes ✅          |
| floor.L.fmt | $fd, $fs            | MIPS III      |                 | Yes ✅            | Yes ✅          |
| floor.W.fmt | $fd, $fs            | MIPS II       |                 | Yes ✅            | Yes ✅          |
| ins         | $rt, $rs, size, pos | MIPS R2       |                 | Yes ✅            | Yes ✅          |
| j           | address             | MIPS I        |                 | Yes ✅            | Yes ✅          |
| jal         | address             | MIPS I        |                 | Yes ✅            | Yes ✅          |
| jalr        | $rs                 | MIPS I        |                 | Yes ✅            | Yes ✅          |
| jalx        | address             | MIPS I        |                 | Yes ✅            | Yes ✅          |
| jr          | $rs                 | MIPS I        |                 | Yes ✅            | Yes ✅          |
| lb          | $rt, offset($rs)    | MIPS I        |                 | Yes ✅            | Yes ✅          |
| lbh         | $rt, offset($rs)    | MIPS I        |                 | Yes ✅            | Yes ✅          |
| ldc1        | $ft, offset($rs)    | MIPS I        |                 | Yes ✅            | No ❌           |
| ldc2        | $rt, offset($rs)    | MIPS I        |                 | No ❌             | No ❌           |
| ldxc1       | $fd, $rt($rs)       | MIPS I        |                 | Yes ✅            | No ❌           |
| lh          | $rt, offset($rs)    | MIPS I        |                 | Yes ✅            | Yes ✅          |
| lhu         | $rt, offset($rs)    | MIPS I        |                 | Yes ✅            | Yes ✅          |
| lw          | $rt, offset($rs)    | MIPS I        |                 | Yes ✅            | Yes ✅          |
| lwc1        | $ft, offset($rs)    | MIPS I        |                 | Yes ✅            | No ❌           |
| lwc2        | $rt, offset($rs)    | MIPS I        |                 | No ❌             | No ❌           |
| lwxc1       | $fd, $rt($rs)       | MIPS I        |                 | Yes ✅            | No ❌           |
| lui         | $rt, immediate      | MIPS I        |                 | Yes ✅            | Yes ✅          |
| madd        | $rs, $rt            | MIPS R1       | MIPS R6         | Yes ✅            | Yes ✅          |
| maddu       | $rs, $rt            | MIPS R1       | MIPS R6         | Yes ✅            | Yes ✅          |
| madd.fmt    | $fd, $fr, $fs, $ft  | MIPS I        |                 | Yes ✅            | No ❌           |
| mfc0        | $rt, $rd            | MIPS I        |                 | Yes ✅            | Yes ✅          |
| mfc0        | $rt, $rd, select    | MIPS I        |                 | No ❌             | No ❌           |
| mfc1        | $rt, $rd            | MIPS I        |                 | Yes ✅            | Yes ✅          |
| mtc0        | $rt, $rd            | MIPS I        |                 | Yes ✅            | Yes ✅          |
| mtc0        | $rt, $rd, select    | MIPS I        |                 | No ❌             | No ❌           |
| mtc1        | $rt, $rd            | MIPS I        |                 | Yes ✅            | Yes ✅          |
| mfhi        | $rd                 | MIPS I        |                 | Yes ✅            | Yes ✅          |
| mflo        | $rd                 | MIPS I        |                 | Yes ✅            | Yes ✅          |
| mthi        | $rs                 | MIPS I        |                 | Yes ✅            | Yes ✅          |
| mtlo        | $rs                 | MIPS I        |                 | Yes ✅            | Yes ✅          |
| movf.fmt    | $fd, $fs, cc        | MIPS I        | MIPS R6         | No ❌             | No ❌           |
| movn        | $rd, $rs, $rt       | MIPS IV       | MIPS R6         | Yes ✅            | Yes ✅          |
| movn.fmt    | $fd, $fs, $ft       | MIPS IV       | MIPS R6         | No ❌             | No ❌           |
| movt        | $fd, $fs, cc        | MIPS I        | MIPS R6         | No ❌             | No ❌           |
| movz        | $rd, $rs, $rt       | MIPS IV       | MIPS R6         | Yes ✅            | Yes ✅          |
| movz.fmt    | $fd, $fs, $rt       | MIPS IV       | MIPS R6         | No ❌             | No ❌           |
| msub        | $rs, $rt            | MIPS I        | MIPS R6         | Yes ✅            | Yes ✅          |
| msubu       | $rs, $rt            | MIPS I        | MIPS R6         | Yes ✅            | Yes ✅          |
| msub.fmt    | $fd, $fr, $fs, $ft  | MIPS I        |                 | Yes ✅            | No ❌           |
| mul         | $rd, $rs, $rt       | MIPS I        |                 | Yes ✅            | Yes ✅          | 
| mult        | $rs, $rt            | MIPS I        |                 | Yes ✅            | Yes ✅          | 
| multu       | $rs, $rt            | MIPS I        |                 | Yes ✅            | Yes ✅          |
| mul.fmt     | $fd, $fs, $ft       | MIPS I        |                 | Yes ✅            | Yes ✅          |
| neg.fmt     | $fd, $fs, $ft       | MIPS I        |                 | Yes ✅            | Yes ✅          |
| nmadd.fmt   | $fd, $fr, $fs, $ft  | MIPS I        |                 | Yes ✅            | No ❌           |
| nmsub.fmt   | $fd, $fr, $fs, $ft  | MIPS I        |                 | Yes ✅            | No ❌           |
| nor         | $rd, $rs, $rt       | MIPS I        |                 | Yes ✅            | Yes ✅          |
| or          | $rd, $rs, $rt       | MIPS I        |                 | Yes ✅            | Yes ✅          |
| ori         | $rd, $rs, immediate | MIPS I        |                 | Yes ✅            | Yes ✅          |
| recip.fmt*  | $fd, $fs, $ft       | MIPS IV       |                 | Yes ✅            | Yes ✅          |
| round.L.fmt | $fd, $fs, $ft       | MIPS III      |                 | Yes ✅            | Yes ✅          |
| round.W.fmt | $fd, $fs, $ft       | MIPS II       |                 | Yes ✅            | Yes ✅          |
| rsqrt.fmt   | $fd, $fs, $ft       | MIPS I        |                 | Yes ✅            | No ❌           |
| sb          | $rt, offset($rs)    | MIPS I        |                 | Yes ✅            | Yes ✅          |
| sdbbp       | code                | MIPS I        |                 | Yes ✅            | No ❌           |
| sdc1        | $ft, offset($rs)    | MIPS I        |                 | Yes ✅            | No ❌           |
| sdc2        | $rt, offset($rs)    | MIPS I        |                 | No ❌             | No ❌           |
| sdxc1       | $fd, $rt($rs)       | MIPS I        |                 | Yes ✅            | No ❌           |
| sh          | $rt, offset($rs)    | MIPS I        |                 | Yes ✅            | Yes ✅          |
| sll         | $rd, $rt, sa        | MIPS I        |                 | Yes ✅            | Yes ✅          |
| sllv        | $rd, $rt, $rs       | MIPS I        |                 | Yes ✅            | Yes ✅          |
| slt         | $rd, $rs, $rt       | MIPS I        |                 | Yes ✅            | Yes ✅          |
| sltu        | $rd, $rs, $rt       | MIPS I        |                 | Yes ✅            | Yes ✅          |
| sqrt.fmt    | $fd, $fs, $ft       | MIPS I        |                 | Yes ✅            | Yes ✅          |
| sra         | $rd, $rt, shift     | MIPS I        |                 | Yes ✅            | Yes ✅          | 
| srav        | $rd, $rt, $rs       | MIPS I        |                 | Yes ✅            | Yes ✅          | 
| srl         | $rd, $rt, sa        | MIPS I        |                 | Yes ✅            | Yes ✅          |
| srlv        | $rd, $rt, $rs       | MIPS I        |                 | Yes ✅            | Yes ✅          |
| sub         | $rd, $rs, $rt       | MIPS I        |                 | Yes ✅            | Yes ✅          | 
| subu        | $rd, $rs, $rt       | MIPS I        |                 | Yes ✅            | Yes ✅          |
| sub.fmt     | $fd, $fs, $ft       | MIPS I        |                 | Yes ✅            | Yes ✅          |
| sw          | $rt, offset($rs)    | MIPS I        |                 | Yes ✅            | Yes ✅          |
| swc1        | $ft, offset($rs)    | MIPS I        |                 | Yes ✅            | No ❌           |
| swc2        | $rt, offset($rs)    | MIPS I        |                 | No ❌             | No ❌           |
| swxc1       | $fd, $rt($rs)       | MIPS I        |                 | Yes ✅            | No ❌           |
| sync        | none                | MIPS II       |                 | Yes ✅            | No ❌           |
| syscall     | none                | MIPS I        |                 | Yes ✅            | Yes ✅          |
| teq         | $rs, $rt            | MIPS II       |                 | Yes ✅            | Yes ✅          |
| teqi        | $rs, immediate      | MIPS II       | MIPS R6         | Yes ✅            | Yes ✅          |
| tge         | $rs, $rt            | MIPS II       |                 | Yes ✅            | Yes ✅          |
| tgei        | $rs, immediate      | MIPS II       | MIPS R6         | Yes ✅            | Yes ✅          |
| tgeiu       | $rs, immediate      | MIPS II       | MIPS R6         | Yes ✅            | Yes ✅          |
| tgeu        | $rs, $rt            | MIPS II       |                 | Yes ✅            | Yes ✅          |
| tlbp        | none                | MIPS I        |                 | Yes ✅            | No ❌           |
| tlbr        | none                | MIPS I        |                 | Yes ✅            | No ❌           |
| tlbwi       | none                | MIPS I        |                 | Yes ✅            | No ❌           |
| tlbwr       | none                | MIPS I        |                 | Yes ✅            | No ❌           |
| tlt         | $rs, $rt            | MIPS II       |                 | Yes ✅            | Yes ✅          |
| tlti        | $rs, immediate      | MIPS II       | MIPS R6         | Yes ✅            | Yes ✅          |
| tltiu       | $rs, immediate      | MIPS II       | MIPS R6         | Yes ✅            | Yes ✅          |
| tltu        | $rs, $rt            | MIPS II       |                 | Yes ✅            | Yes ✅          |
| tne         | $rs, $rt            | MIPS II       |                 | Yes ✅            | Yes ✅          |
| tnei        | $rs, immediate      | MIPS II       | MIPS R6         | Yes ✅            | Yes ✅          |
| trunc.L.fmt | $fd, $fs            | MIPS III      |                 | Yes ✅            | Yes ✅          |
| trunc.W.fmt | $fd, $fs            | MIPS II       |                 | Yes ✅            | Yes ✅          |
| wait        | none                | MIPS I        |                 | Yes ✅            | Yes ✅          |
| wrpgpr      | $rd, $rt            | MIPS R2       |                 | Yes ✅            | No ❌           |
| wsbh        | $rd, $rt            | MIPS R2       |                 | Yes ✅            | No ❌           |
| xor         | $rd, $rs, $rt       | MIPS I        |                 | Yes ✅            | Yes ✅          |
| xori        | $rd, $rs, immediate | MIPS I        |                 | Yes ✅            | Yes ✅          |

**`recip.fmt` was added in MIPS IV, then removed for MIPS32 Release 1 (though available in MIPS64 Release 1), then restored to both MIPS32 and MIPS64 in Release 2. In Zarem it is simply available starting in MIPS IV, then remains in all versions thereafter.*

***If this list is missing any MIPS instructions, please submit an issue with the name of the instruction(s)*

### Pseudo-Instructions

| Instruction Name | Arg Pattern | MIPS Versions | 
| ----------- | ------------- | ---------------- |
| abs         | $rt, $rs | All |
| b           | offset | All |
| bal         | offset | All |
| blt         | $rs, $rt, offset | All |
| la          | address | All |
| li          | immediate | All |
| move        | $rt, $rs | All |
| nop         | none | All |
| sge         | $rd, $rs, $rt | All |
| ssnop       | none | All |
