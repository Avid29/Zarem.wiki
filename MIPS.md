# MIPS Versions

### MIPS ISA (The Classic Era)

The original MIPS versions were cumulative; each new version generally added instructions while maintaining backward compatibility. The most significant jump occurred between MIPS II and MIPS III, when the architecture expanded the register size and addressing space from 32-bit to 64-bit. A new set of double-word instructions were also added for arithmetic operations while leaving the original 32-bit to maintain backwards compatibility.

Each of these versions are supported by Zarem.

| Version           | MIPS I        | MIPS II      | MIPS III      | MIPS IV      | MIPS V        |
| ----------------- | ------------- | ------------ | ------------- | ------------ | ------------- |
| 32-Bit            | Supported ✅ | Supported ✅ | Supported ✅ | Supported ✅ | Supported ✅ |
| 64-Bit            | N/A           | N/A          | Supported ✅ | Supported ✅ | Supported ✅ |

### MIPS32 & MIPS64 (The "Modern" Era)

In 1999, MIPS Technologies consolidated the previous versions into two distinct tracks: MIPS32 (for embedded/32-bit) and MIPS64 (for high-performance/64-bit). This era is defined by "Releases" rather than Roman numerals. Until release 6, these versions also maintained backwards compatibility with both the classic released and each other.

Below is the table for which of these versions are currently supported by Zarem.

| Version   | Release 1    | Release 2     | Release 3     | Release 5    | Release 6    |
| --------- | ------------ | ------------- | ------------- | ------------ | ------------ | 
| MIPS32    | Supported ✅ | Supported ✅ | Planned ⏳   | Planned ⏳   | Planned ⏳  |
| MIPS64    | Supported ✅ | Supported ✅ | Planned ⏳   | Planned ⏳   | Planned ⏳  |

