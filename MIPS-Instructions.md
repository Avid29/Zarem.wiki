| Instruction | MIPS Versions | Assembler Support | Emulator Support |
| ----------- | ------------- | ----------------- | ---------------- |
| sll $rd, $rt, sa | All | Yes ✅ | Yes ✅ |
| srl $rd, $rt, sa | All | Yes ✅ | Yes ✅ |
| sra $rd, $rt, sa | All | Yes ✅ | Yes ✅ |
| sllv $rd, $rt, $rs | All | Yes ✅ | Yes ✅ |
| srlv $rd, $rt, $rs | All | Yes ✅ | Yes ✅ |
| srav $rd, $rt, $rs | All | Yes ✅ | Yes ✅ |
| jr $rs | All | Yes ✅ | WIP ⚠️ |
| jalr $rs | All | Yes ✅ | WIP ⚠️ |
| movz $rd $rs $rt | 1 to 5 | No ❌ | No ❌ |
| movn $rd $rs $rt | 1 to 5 | No ❌ | No ❌ |
| syscall | All | Yes ✅ | Yes ✅ |
| break | All | Yes ✅ | Yes ✅ |
| sync | All | Yes ✅ | No ❌ |
| mfhi $rd | All | Yes ✅ | Yes ✅ |
| mthi $rd | All | Yes ✅ | Yes ✅ |
| mflo $rd | All | Yes ✅ | Yes ✅ |
| mtlo $rd | All | Yes ✅ | Yes ✅ |
| mult $rs, $rt | All | Yes ✅ | Yes ✅ |
| multu $rs, $rt | All | Yes ✅ | Yes ✅ |
| div $rs, $rt | All | Yes ✅ | Yes ✅ |
| divu $rs, $rt | All | Yes ✅ | Yes ✅ |
| add $rd, $rs, $rt | All | Yes ✅ | Yes ✅ |
| addu $rd, $rs, $rt | All | Yes ✅ | Yes ✅ |
| sub $rd, $rs, $rt | All | Yes ✅ | Yes ✅ |
| subu $rd, $rs, $rt | All | Yes ✅ | Yes ✅ |
| and $rd, $rs, $rt | All | Yes ✅ | Yes ✅ |
| or $rd, $rs, $rt | All | Yes ✅ | Yes ✅ |
| xor $rd, $rs, $rt | All | Yes ✅ | Yes ✅ |
| nor $rd, $rs, $rt | All | Yes ✅ | Yes ✅ |
| slt $rd, $rs, $rt | All | Yes ✅ | Yes ✅ |
| sltu $rd, $rs, $rt | All | Yes ✅ | Yes ✅ |
| tge $rs, $rt | All | Yes ✅ | Yes ✅ |
| tgeu $rs, $rt | All | Yes ✅ | Yes ✅ |
| tlt $rs, $rt | All | Yes ✅ | Yes ✅ |
| tltu $rs, $rt | All | Yes ✅ | Yes ✅ |
| teq $rs, $rt | All | Yes ✅ | Yes ✅ |
| tne $rs, $rt | All | Yes ✅ | Yes ✅ |
| madd $rs, $rt | 1 to 5 | Yes ✅ | Yes ✅ |
| msub $rs, $rt | 1 to 5 | Yes ✅ | Yes ✅ |
| mul $rd, $rs, $rt | 1 to 5 | Yes ✅ | Yes ✅ |