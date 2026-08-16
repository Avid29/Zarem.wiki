# Getting Started with Zarem and MIPS

Welcome to **Zarem**, a specialized IDE for assembly development and emulation. This guide will walk you through setting up your first MIPS project and executing a "Hello World" program.

### Creating Your First Project

To begin coding, you must first initialize a project environment. You can do this in three ways:

1. **Menu Bar:** Navigate to File > New > New Project.
2. **Explorer View:** Click Create New Project (visible when no folder is open).
3. **Shortcut:** Press Ctrl + Shift + N.

### Configuration Options

When creating a project, you will need to specify the following:
1. **Project Name:** The title of your work (a sub-folder will be created automatically).
2. **Location:** The directory where your project files will reside.
3. **MIPS Version:** Determines the available instruction set. See the [MIPS Instruction List](https://github.com/Avid29/Zarem/wiki/MIPS-Cheatsheet#mips-instruction-list) for compatibility details.
4. **Module Format:** Currently, Zarem exclusively supports ELF (Executable and Linkable Format).

## Tutorial: Hello World

Unlike high-level languages, assembly requires manual management of memory and system calls. Because Zarem does not automatically link a startup module, you are responsible for defining both the entry point **and the exit logic**.

### 1. Defining the Entry Point

Zarem boots the emulator by looking for a specific **global** label: `entry`. While the assembler defaults to the .text section, it is best practice to define it explicitly.

```asm
.globl entry
.text
    entry:
```

### 2. Storing the String
Data like text strings must be stored in the `.data` section of memory. We use the `.asciiz` directive, which automatically adds a null terminator (`\0`) to the end of the string. This is essential for the print syscall to know where to stop.

```asm
.data
hello_world_str:
    .asciiz "Hello World"
```

### 3. The Print Syscall
To output text, we interface with Zarem's trap handler using a syscall. To print:

* Load the Service Code (`3`) into register `$v0`.
* Load the Memory Address of your string into register `$a0`.

```asm
la   $a0, hello_world_str  # Load address of the string
la   $a2, 0                # Specify ASCII encoding for printing
xori $v0, $zero, 3         # Service code 3: Print String
syscall
```

### 4. Exiting Gracefully
If you don't explicitly stop the CPU, it will continue executing whatever bits are left in memory, leading to crashes or "undefined behavior." Use syscall `9` to terminate the process.

```asm
xori $v0, $zero, 9        # Service code 9: Exit
syscall
```
## Final Code Implementation

Combine the segments above into a single file (e.g., `main.asm`). Note that the `.data` section can be placed after, before, or interspersed within the `.text` section, it's just a matter of preference (though interspersed may be inconvenient).

```asm
.globl entry
.text
entry:
    # Print the string to console
    la   $a0, hello_world_str
    la   $a2, 0
    xori $v0, $zero, 3
    syscall

    # Exit the program gracefully
    xori $v0, $zero, 9
    syscall

.data
hello_world_str:
    .asciiz "Hello World! Welcome to Zarem."
```

### Running the code

Once your code is written, select `Debug > Start Without Debugging` on the menu bar to begin execution.

A console window will open to show program output.
