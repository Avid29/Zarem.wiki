# Real Instructions
| Instruction Name | Arg Pattern | MIPS Versions | Assembler Support | Emulator Support |
| ----------- | ------------- | ----------------- | ---------------- | ---------------- |
| abs.fmt     | $fd, $fs, $ft | All | Yes ✅ | Yes ✅ |
| add         | $rd, $rs, $rt | All | Yes ✅ | Yes ✅ |
| addi        | $rd, $rs, immediate | All | Yes ✅ | Yes ✅ |
| addu        | $rd, $rs, $rt | All | Yes ✅ | Yes ✅ |
| addui       | $rd, $rs, immediate | All | Yes ✅ | Yes ✅ |
| add.fmt     | $fd, $fs, $ft | All | Yes ✅ | Yes ✅ |
| and         | $rd, $rs, $rt | All | Yes ✅ | Yes ✅ |
| andi        | $rd, $rs, $rt | All | Yes ✅ | Yes ✅ |
| beq         | $rs, $rt, offset | All | Yes ✅ | Yes ✅ |
| bgez        | $rs, offset | All | Yes ✅ | Yes ✅ |
| bgezall     | $rs, offset | 1 to 5 | Yes ✅ | Yes ✅ |
| bgezl       | $rs, offset | 1 to 5 | Yes ✅ | Yes ✅ |
| bgtz        | $rs, offset | All | Yes ✅ | Yes ✅ |
| bitswap     | $rd, $rt    | 6   | No ❌ | No ❌ | 
| blez        | $rs, offset | All | Yes ✅ | Yes ✅ |
| bltz        | $rs, offset | All | Yes ✅ | Yes ✅ |
| bltzall     | $rs, offset | 1 to 5 | Yes ✅ | Yes ✅ |
| bltzl       | $rs, offset | 1 to 5 | Yes ✅ | Yes ✅ |
| bne         | $rs, $rt, offset | All | Yes ✅ | Yes ✅ |
| break       | none | All | Yes ✅ | Yes ✅ |
| ceil.L.fmt  | $fd, $fs | All | Yes ✅ | Yes ✅ |
| ceil.W.fmt  | $fd, $fs | All | Yes ✅ | Yes ✅ |
| clo         | none | 1 to 5 | Yes ✅ | Yes ✅ |
| clz         | none | 1 to 5 | Yes ✅ | Yes ✅ |
| cvt.D.fmt  | $fd, $fs | All | Yes ✅ | Yes ✅ |
| cvt.L.fmt  | $fd, $fs | All | Yes ✅ | Yes ✅ |
| cvt.S.fmt  | $fd, $fs | All | Yes ✅ | Yes ✅ |
| cvt.W.fmt  | $fd, $fs | All | Yes ✅ | Yes ✅ |
| deret       | none | All | Yes ✅ | Yes ✅ |
| di          | none | All | Yes ✅ | Yes ✅ |
| di          | $rt | All | Yes ✅ | Yes ✅ |
| div         | $rs, $rt | All | Yes ✅ | Yes ✅ | 
| divu        | $rs, $rt | All | Yes ✅ | Yes ✅ |
| div.fmt     | $fd, $fs, $ft | All | Yes ✅ | Yes ✅ | 
| ei          | none | All | Yes ✅ | Yes ✅ |
| ei          | $rt | All | Yes ✅ | Yes ✅ |
| eret        | none | All | Yes ✅ | Yes ✅ |
| ext         | $rt, $rs, size, pos | All | Yes ✅ | Yes ✅ |
| floor.L.fmt | $fd, $fs | All | Yes ✅ | Yes ✅ |
| floor.W.fmt | $fd, $fs | All | Yes ✅ | Yes ✅ |
| ins         | $rt, $rs, size, pos | All | Yes ✅ | Yes ✅ |
| j           | address | All | Yes ✅ | Yes ✅ |
| jal         | address | All | Yes ✅ | Yes ✅ |
| jalr        | $rs | All | Yes ✅ | Yes ✅ |
| jalx        | address | All | Yes ✅ | Yes ✅ |
| jr          | $rs | All | Yes ✅ | Yes ✅ |
| lb          | $rt, offset($rs) | All | Yes ✅ | Yes ✅ |
| lbh         | $rt, offset($rs) | All | Yes ✅ | Yes ✅ |
| ldc1        | $ft, offset($rs) | All | Yes ✅ | No ❌ |
| ldc2        | $rt, offset($rs) | All | No ❌ | No ❌ |
| ldxc1       | $fd, $rt($rs) | All | Yes ✅ | No ❌ |
| lh          | $rt, offset($rs) | All | Yes ✅ | Yes ✅ |
| lhu         | $rt, offset($rs) | All | Yes ✅ | Yes ✅ |
| lw          | $rt, offset($rs) | All | Yes ✅ | Yes ✅ |
| lwc1        | $ft, offset($rs) | All | Yes ✅ | No ❌ |
| lwc2        | $rt, offset($rs) | All | No ❌ | No ❌ |
| lwxc1       | $fd, $rt($rs) | All | Yes ✅ | No ❌ |
| lui         | $rt, immediate | All | Yes ✅ | Yes ✅ |
| madd        | $rs, $rt | 1 to 5 | Yes ✅ | Yes ✅ |
| maddu       | $rs, $rt | 1 to 5 | Yes ✅ | Yes ✅ |
| madd.fmt    | $fd, $fr, $fs, $ft | All | Yes ✅ | No ❌ |
| mfc0        | $rt, $rd | All | Yes ✅ | Yes ✅ |
| mfc0        | $rt, $rd, select | All | No ❌ | No ❌ |
| mfc1        | $rt, $rd | All | Yes ✅ | Yes ✅ |
| mtc0        | $rt, $rd | All | Yes ✅ | Yes ✅ |
| mtc0        | $rt, $rd, select | All | No ❌ | No ❌ |
| mtc1        | $rt, $rd | All | Yes ✅ | Yes ✅ |
| mfhi        | $rd | All | Yes ✅ | Yes ✅ |
| mflo        | $rd | All | Yes ✅ | Yes ✅ |
| mthi        | $rs | All | Yes ✅ | Yes ✅ |
| mtlo        | $rs | All | Yes ✅ | Yes ✅ |
| movf.fmt    | $fd, $fs, cc | 1 to 5 | No ❌ | No ❌ |
| movn        | $rd, $rs, $rt | 1 to 5 | No ❌ | No ❌ |
| movn.fmt    | $fd, $fs, $rt | 1 to 5 | No ❌ | No ❌ |
| movt        | $fd, $fs, cc | 1 to 5 | No ❌ | No ❌ |
| movz        | $rd, $rs, $rt | 1 to 5 | No ❌ | No ❌ |
| movz.fmt    | $fd, $fs, $rt | 1 to 5 | No ❌ | No ❌ |
| msub        | $rs, $rt | 1 to 5 | Yes ✅ | Yes ✅ |
| msubu       | $rs, $rt | 1 to 5 | Yes ✅ | Yes ✅ |
| msub.fmt    | $fd, $fr, $fs, $ft | All | Yes ✅ | No ❌ |
| mul         | $rd, $rs, $rt | All | Yes ✅ | Yes ✅ | 
| mult        | $rs, $rt | All | Yes ✅ | Yes ✅ | 
| multu       | $rs, $rt | All | Yes ✅ | Yes ✅ |
| mul.fmt     | $fd, $fs, $ft | All | Yes ✅ | Yes ✅ |
| neg.fmt     | $fd, $fs, $ft | All | Yes ✅ | Yes ✅ |
| nmadd.fmt   | $fd, $fr, $fs, $ft | All | Yes ✅ | No ❌ |
| nmsub.fmt   | $fd, $fr, $fs, $ft | All | Yes ✅ | No ❌ |
| nor         | $rd, $rs, $rt | All | Yes ✅ | Yes ✅ |
| or          | $rd, $rs, $rt | All | Yes ✅ | Yes ✅ |
| ori         | $rd, $rs, $rt | All | Yes ✅ | Yes ✅ |
| recip.fmt   | $fd, $fs, $ft | All | Yes ✅ | Yes ✅ |
| round.L.fmt | $fd, $fs, $ft | All | Yes ✅ | Yes ✅ |
| round.W.fmt | $fd, $fs, $ft | All | Yes ✅ | Yes ✅ |
| rsqrt.fmt   | $fd, $fs, $ft | All | Yes ✅ | No ❌ |
| sb          | $rt, offset($rs) | All | Yes ✅ | Yes ✅ |
| sdbbp       | code | All | Yes ✅ | No ❌ |
| sdc1        | $ft, offset($rs) | All | Yes ✅ | No ❌ |
| sdc2        | $rt, offset($rs) | All | No ❌ | No ❌ |
| sdxc1       | $fd, $rt($rs) | All | Yes ✅ | No ❌ |
| sh          | $rt, offset($rs) | All | Yes ✅ | Yes ✅ |
| sll         | $rd, $rt, sa | All | Yes ✅ | Yes ✅ |
| sllv        | $rd, $rt, $rs | All | Yes ✅ | Yes ✅ |
| slt         | $rd, $rs, $rt | All | Yes ✅ | Yes ✅ |
| sltu        | $rd, $rs, $rt | All | Yes ✅ | Yes ✅ |
| sqrt.fmt    | $fd, $fs, $ft | All | Yes ✅ | Yes ✅ |
| sra         | $rd, $rt, shift | All | Yes ✅ | Yes ✅ | 
| srav        | $rd, $rt, $rs | All | Yes ✅ | Yes ✅ | 
| srl         | $rd, $rt, sa | All | Yes ✅ | Yes ✅ |
| srlv        | $rd, $rt, $rs | All | Yes ✅ | Yes ✅ |
| sub         | $rd, $rs, $rt | All | Yes ✅ | Yes ✅ | 
| subu        | $rd, $rs, $rt | All | Yes ✅ | Yes ✅ |
| sub.fmt     | $fd, $fs, $ft | All | Yes ✅ | Yes ✅ |
| sw          | $rt, offset($rs) | All | Yes ✅ | Yes ✅ |
| swc1        | $ft, offset($rs) | All | Yes ✅ | No ❌ |
| swc2        | $rt, offset($rs) | All | No ❌ | No ❌ |
| swxc1       | $fd, $rt($rs) | All | Yes ✅ | No ❌ |
| sync        | none | All | Yes ✅ | No ❌ |
| syscall     | none | All | Yes ✅ | Yes ✅ |
| teq         | $rs, $rt | All | Yes ✅ | Yes ✅ |
| teqi        | $rs, immediate | 2 to 5 | Yes ✅ | Yes ✅ |
| tge         | $rs, $rt | 2 to 6 | Yes ✅ | Yes ✅ |
| tgei        | $rs, immediate | 2 to 5 | Yes ✅ | Yes ✅ |
| tgeiu       | $rs, immediate | 2 to 5 | Yes ✅ | Yes ✅ |
| tgeu        | $rs, $rt | 2 to 6 | Yes ✅ | Yes ✅ |
| tlbp        | none | All | Yes ✅ | No ❌ |
| tlbr        | none | All | Yes ✅ | No ❌ |
| tlbwi       | none | All | Yes ✅ | No ❌ |
| tlbwr       | none | All | Yes ✅ | No ❌ |
| tlt         | $rs, $rt | 2 to 6 | Yes ✅ | Yes ✅ |
| tlti        | $rs, immediate | 2 to 5 | Yes ✅ | Yes ✅ |
| tltiu       | $rs, immediate | 2 to 5 | Yes ✅ | Yes ✅ |
| tltu        | $rs, $rt | 2 to 6 | Yes ✅ | Yes ✅ |
| tne         | $rs, $rt | 2 to 6 | Yes ✅ | Yes ✅ |
| tnei        | $rs, immediate | 2 to 5 | Yes ✅ | Yes ✅ |
| trunc.L.fmt | $fd, $fs | All | Yes ✅ | Yes ✅ |
| trunc.W.fmt | $fd, $fs | All | Yes ✅ | Yes ✅ |
| wait        | none | All | Yes ✅ | Yes ✅ |
| wrpgpr      | $rd, $rt | All | Yes ✅ | No ❌ |
| wsbh        | $rd, $rt | All | Yes ✅ | No ❌ |
| xor         | $rd, $rs, $rt | All | Yes ✅ | Yes ✅ |
| xori        | $rd, $rs, $rt | All | Yes ✅ | Yes ✅ |

**If this list is missing any MIPS instructions, please submit an issue with the name of the instruction(s)*

# Pseudo-Instructions
| Instruction Name | Arg Pattern | MIPS Versions | Supported | 
| ----------- | ------------- | ---------------- | --------- |
| abs         | $rt, $rs | All | Yes ✅ | Yes ✅ |
| b           | offset | All | Yes ✅ | Yes ✅ |
| bal         | offset | All | Yes ✅ | Yes ✅ |
| blt         | $rs, $rt, offset | All | Yes ✅ | Yes ✅ |
| la          | address | All | Yes ✅ | Yes ✅ |
| li          | immediate | All | Yes ✅ | Yes ✅ |
| move        | $rt, $rs | All | Yes ✅ | Yes ✅ |
| nop         | none | All | Yes ✅ | Yes ✅ |
| sge         | $rd, $rs, $rt | All | Yes ✅ | Yes ✅ |
| ssnop       | none | All | Yes ✅ | Yes ✅ |
