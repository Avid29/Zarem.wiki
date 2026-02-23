## Creating a project

Step one is to create a project. This can be done either by going to "File > New > New Project" on the title bar, clicking "Create New Project" on the explorer view when no project/folder is open, or with the keyboard short cut `Ctrl + Shift + N`.

There are currently very few project options. Just give your project a name, select a folder for it to be created in (a new folder with the projects name will be created in that folder), select a MIPS version, and a module format.

### MIPS Version

The MIPS version will slightly vary which instructions are available to you. For a list of instructions and which version they exist in, you can refer to the [MIPS instruction list](https://github.com/Avid29/Zarem/wiki/MIPS-Instructions-List).

### Module Format

Currently the only format option is ELF (Executable and Linkable Format).

## Zarem / MIPS Hello World

There's 3 components typically needed for a hello world program:

1. The entry-point
2. "Hello World" String
3. The print string syscall

Zarem adds one component because it does not link in a startup module

4. Exit process

### The entry-point

Zarem looks for the label `entry` as the entry point when it boots the MIPS emulator. The default assembler section is `.text`, but it doesn't hurt to clarify.

```asm
.text
    entry:
```

### The "Hello World" string

The "Hello World" string needs to be declared somewhere in the module in order to be printed during runtime. Zarem uses the typical `.ascii` and `.asciiz` directives for declaring a char array and a null-terminated string respectively.

```asm
.data
hello_world_str:
    .asciiz "Hello World"
```

### The print call

Currently, Zarem has only one "trap handler" for processing syscalls. For more information on the available syscalls, see the [Syscall Table](https://github.com/Avid29/Zarem/wiki/Syscall-Table), but what we need to know right now is that to print our string we will use syscall code `4`, and we will store the address of the string we'd like to print in `$a0`.

```asm
la   $a0, $zero, hello_world_str
xori $v0, $zero, 4
syscall
```

### Exiting gracefully

Syscall code `10` ends the emulation. We must call it at the end of processes, or they may enter memory that is not intended to execute resulting in unexpected behavior

```asm
xori $v0, $zero, 10
syscall
```

### Putting it all together

```asm
# Declare the entry point as the start of the text section
.text
entry:

# Call the print string syscall with the hello world string as the argument
la   $a0, $zero, hello_world_str
xori $v0, $zero, 4
syscall

# Exit gracefully 
xori $v0, $zero, 10
syscall

# Declare the hello world string in the data section
.data
hello_world_str:
    .asciiz "Hello World"
```