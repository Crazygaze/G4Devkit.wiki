[TOC]

# Overview

## Registers

In general, the registers are mostly general purpose, and the instruction set does not impose many restrictions on what registers can be used with what instructions.

* **r0**..**r10** - General purpose registers
* **r11** (ds) - Used as a base register for data.
* **r12** (ip) - Used as a scratch register
* **r13** (sp) - Stack pointer
* **r14** (lr) - Link register (return address)
* **r15** (pc) - Link register (return address)

There are also 16 floating point registers, named **f0**..**f15**.
* Internally they are double precision (64 bits), but the instruction set can transparently treat them as single or double precision, as desired.

### Flags register

The flags register is not available to as a normal register. There are 2 instructions used to read or write to the flags registers, but that's mostly used when coding an operating system.

Bit         | Meaning
----------|--------------------------------
31      | Negative
30      | Zero
29      | Carry
28      | Overflow
27      | IRQ disabled (While this bit is set, no IRQs will be raised)
26      | Supervisor (If is set, then the cpu is in Supervisor mode)
25      | Reserved
24      | Reserved
23..16| Read key (explained in the [[MMU]] section) 
15..8  | Write key (explained in the [[MMU]] section)
7..0    | Execute key (explained in the [[MMU]] section) 

Although the flags register has the usual bits (Carry,Negative,etc) that in most architectures are changed by any arithmetic instruction, in the APCPU architecture, for performance reasons, those bits are only changed by a small number of instructions, such as the 'cmp' and `fcmp` instructions.

This might change in the future, especially to support 64 bits arithmetic.

### CPU Modes

At any time, the cpu can be running in either User, or Supervisor mode.
Supervisor mode allows unrestricted access to the system, while User mode has limited access. This makes it possible to create real operating systems, where a buggy or malicious process can't crash the system.

Differences between modes:

* Supervisor
	* Can execute any instruction
	* Unrestricted access to the system resources by default.
		* While in Supervisor mode, you set or remove some restrictions at will for the Supervisor mode itself. This helps catch kernel bugs, by only giving true unrestricted access to small blocks of code that need it.
* User mode
	* Can't execute privileged instructions.
	* Can only read,write,or execute memory as set while in Supervisor mode

## Load/Store philosophy

The instruction set mostly follows a Load/Store principle, except for a very few specialized instruction that are either meant to accelerate common things or very system specific.

This means that there are a few specialized instructions to read from and write to memory, while the rest of the instructions operates with registers and/or immediate values.

For example, you can't directly add two variable that are located in memory. You need to load their values to registers, add them, then store the result back to memory.
For example, the following piece of assembly adds 2 variables, and stores the result in another variable:

    ldr r0, [var1] ; Load var1
    ldr r1, [var2] ; Load var2
    add r0, r0, r1 ; Add both variables into register r0. (r0 = r0 + r1)
    str [var3], r0 ; Save the result into var3

The first parameter is always the destination, if applicable.

    add r0, r1, r2 ; Same as r0 = r1 + r2
    str [var], 0 ; Same as [var] = 0
    ldr r0, [var] ; Same as r0 = [var]

## Limitations

Unlike some other instructions sets, the APCPU instruction set tries not to expose typical hardware limitations to the programmer, such as limited ranges for immediate parameters
Although this complicates the encoding in some situations to account for all the variations, it is hidden from the typical programmer.
You will only need to know the instruction encoding if you want to code your own compilers or other tools.

# Conventions

Both instructions and register names are lower case. This makes it faster to type. No need to hold SHIFT or press CAPS LOCK.

## Instruction parameters

### Parameter naming conventions

Name  | Meaning
--------------|------------
**r**XXXX | When an instruction parameter start with an **r** it means it's an integer register
**f**XXXX | When an instruction parameter start with an **f** it means it's an floating point register
rdest/rdst  | Register that will have the result of an instruction
rsource/rsrc/rop1/rop2 | Registers used as source operands 1 and/or 2.
imm | Immediate value (A number)

To simplify things when listing all the variations of an instruction, the several types of accepted parameters are separated by **/**

`add rdst, rop1, rop2/imm` The Third parameter can be a register or an immediate

Some instruction variations have suffixes or prefixes, which are list as for example:

`(s/u)mul r0, r1, r2` Signed or Unsigned  multiplication. `smul` or `umul`

### Register list parameters

Some instructions take a register list as a parameters.
Individual registers can be specified in the list, or a register range.
Some instructions also accept specifying the flags register in the register list.

Some examples:

Format           | Meaning
------------------|------------
`{r0,r1}`          | Register r0 and r1
`{r0, r5-r10}`  | Register r0, and r5 to r10
`{flags,r0,r1}` | The Flags register, r0, and r1

Some floating point instructions accept a register list of floating point registers, following the same formats as above, except the flags register is not allowed in such list

Format       | Meaning
---------------|------------
`{f0,f2-f10}` | Register f0, and f2 to f10

**Some notes**

* Mixing integer and floating point registers in a register list parameter is not allowed.
* A range needs to be specified from lower to higher.
    * `{r0-r4}` Valid
    * `{r4-r0}` Invalid
* The order the registers appear doesn't affect the instruction. For example, the following two formats produce the same result
    * `{r0,r1}`
    * `{r1,r0}`

### Memory access

Instruction parameters that imply memory access are specified within `[...]`.
A couple of formats are allowed, depending on the instruction:

Format       | Meaning
---------------|-------------
`[reg]`         | The address used for the instruction is the register value
`[reg+imm]`| The address used for the instruction is the "register value + immediate"
`[label]`       | The address for the instruction is the address of specified variable
`[label + immediate]`   | The address for the instruction is the address of specified variable + the specified offset

Whenever an instruction format shows a parameter as `[address]`, it means that parameter can be any kind of address (or any kind of address supported by that instruction)

## Pseudo instructions

Some assembly instructions are what we call pseudo instructions.

A pseudo instruction is an instruction that doesn't really exist in the architecture, and the assembler puts together whatever instructions it needs to implement that behavior.

# Instructions

## Basic instructions

Name  | Meaning
----------|------------
`and rdst, rop1, rop2/imm` | Logical AND
`eor rdst, rop1, rop2/imm`  | Exclusive OR
`sub rdst, rop1, rop2/imm` | Subtraction
`rsb rdst, rop1, rop2/imm` | Reverse subtraction
`add rdst, rop1, rop2/imm` | Addition
`or rdst, rop1, rop2/imm` | Logical OR
`sll rdst, rop1, rop2/imm` | Shift left logical (For left shifts there is no difference between logical or arithmetic, so it's the same instruction)
`srl rdst, rop1, rop2/imm` | Shift right logical
`sra rdst, rop1, rop2/imm` | Shift right arithmetic
- | -
`not rdst, rsrc` | Bitwise NOT. Register rdst will contain the negation (bitwise) of rsrc
`nop`               | A instruction which does nothing. Used mostly by the compiler or debuggers, to patch code.
- | -
`mov rdst, rsrc/imm` | Moves a register or immediate to another register. `rdst = src`


## Multiplication and division

The destination register for the multiplication ir division can be a single register or a pair. This allows the following:

* For a multiplication, the result of multiplying 2 32bits is 64 bits.
* For a division, the register pair allows getting the remainder and quotient

Instruction  | Meaning
----------|------------
`(s/u)mul rdst, rop1, rop2/imm` | Signed or Unsigned multiply (Result is 32 bits)
`(s/u)mul rdstHi:rdstLow, rop1, rop2/imm` | Signed or Unsigned multiply (Result is 64 bits)
`(s/u)div rdst, rop1, rop2/imm` | Signed/Unsigned division. Only the quotient is kept
`(s/u)div rRem:rQuot, rop1, rop2/imm` | Signed/Unsigned division. Remainder in rRem. Quotient in rQuot

**Examples**

Example | Meaning
----------|------------
`smul r0, r1, r2` | r0 = r1 * r2 . Signed multiply. Only the lowest 32 bits of the result are kept.
`smul r3:r0, r1 ,r2` |  r3:r0 = r1*r2 . Signed multiply. The result saved with full resolution (64 bits). r0 contains the lower 32 bits
`sdiv r0, r1, r2` | r0 = r1 / r2 . Signed division. Only the quotient is kept.
`sdiv r3:r0, r1, r2` | Signed division. r3 will have the remainder. r0 will have the quotient.

## Memory Access

### Simple load/store

Two instructions (and its variations) are used to load data to a register and write data from a register.
For both instructions, the format for the memory address parameter can be of any of the memory access formats.

Instruction | Meaning
--------------|-----------
`str [address], rsrc`   | Stores a register value into the specified address
`str [address], imm`  | Stores an immediate value into the specified address
`ldr rdst, [address]`   | Loads a value from the specified address into the specified register

Both `str` and `ldr` can have a suffix to specify the type of the data to read/write

Suffix | Meaning
-------|-----------
`sb` | Signed byte (8 bits)
`ub` | Unsigned byte (8 bits)
`sh` | Signed half-word (16 bits)
`uh` | Unsigned half-word (16 bits)
no suffix | A full word (32 bits)

Examples:

    ldr r0, [var1]  ; Read a full word from [var1]
    ldrsb r0, [var1]  ; Read a signed byte from [var1]

### Multiple Load/Store

Internally, there are several variations that load and store a list of registers, very similar to how the arm does it.
Those are named `stm` and `ldm`, with several variations that are **RARELY used**.

To simplify things, I'm only documenting here 2 pseudo instructions for the variations that most code will need (`stmfd` and `ldmfd`). Those variations are used to push/pop several registers to/from the stack, and therefore named `push` and `pop`.

The stack register is R13 (aka SP), and is implicit in the `push`/`pop` instructions

Instruction                | Meaning
--------------------------|-----------
`push {register list}` | Push all the registers in the list to the stack.
`pop {register list}`   | Pop all the registers in the list from the the stack

These instructions are not suited to push or pop individual registers as function parameters.
It's advisable to use the `str` instruction for that.

### Blocks of memory

Two instructions are provided to accelerate common operations that involve blocks of memory (copying and setting blocks)

Instruction | Meaning
--------------|------------
`memcpy [rdst], [rsrc], rsize` | Copies a block of memory with size `rsize` from address `rsrc` to address `rdst`
`memset [rdst], rval, rsize` | Sets a block of memory with address `rdst` and size `rsize` to the **byte value** `rval`

### Getting the address of a variable/function

Sometimes you need to pass the address of something to a function, or just put it in a register to perform some other operation.

This can be done with the `lea` pseudo instruction (Load Effective Address).

Format                     | Meaning
--------------------------|--------------
`lea rdst, [address]` | Register rdst will contain the address that `[address]` implies.

For example:

    ; Set a variable to an address of some function
    lea r0, [someFunction]  ; Put the adress in r0
    str [funcPtr], r0

    ; Pass a variable pointer to a function
    lea r0, [someVariable]  ; Get the address of the variable
    bl someFunction   ; Call the function. The first parameter is r0, which is the address of the variable

## Branching (aka: Jumping) and function calls

Branching can be done conditionally or unconditionally, and with or without linking (for function calls)

To perform a conditional branch, you need to first use the `cmp` instruction to set the condition bit flags in the Flags Register, then use the indented conditional branch instruction.

A summary of the available instructions

Instruction | Meaning
--------------|---------------------
`cmp rop1, rop2/imm` | Sets the flags register bits according to the result of the `rop1-rop2` subtraction
`b(l)(condition) label/register` | Performs a branch to the specified label or the address in the specified register

The suffix meanings

Suffix     |   Flags checks    | Meaning
-----------|----------------------|------------------
`l`           | - | Branch with link. The address of the next instruction will be copied to registert `lr`. Used for function calls.
`eq`        | `Z=1`                   | Equal
`ne`        | `Z=0`                   | Not equal
`cs`,`hs` | `C=1`                   | Unsigned higher or same
`cc`,`lo`  | `C=0`                   | Unsigned lower
`mi`        | `N=1`                   | Negative
`pl`         | `N=0`                   | Positive
`vs`        | `V=1`                   | Overflow ( *V Set*)
`vc`        | `V=0`                   | No overflow ( *V Clear*)
`hi`         | `C=1 AND Z=0`   | Unsigned higher
`ls`         | `C=0 OR Z=1 `    | Unsigned lower or same
`ge`       | `N=V`                   | Signed greater than or equal
`lt`         | `N != V`                | Signed less than
`gt`        | `Z=0 AND N=V`   | Signed greater than
`le`        | `Z=1 AND N !=V` | Signed less than or equal

### Examples

    cmp r0, r1
    beq doSomething ; Jump to label *doSomething* if r0==r1

    cmp r0,0
    bleq someFunction ; Call function *someFunction* if r0==0

    bl someFunction ; Unconditionally call function *someFunction*

## Floating point instructions

Floating point instructions are relatively simple, and a direct match to what you normally find in an high level language such as C/C++.

Thus, things as specifying rounding modes, exceptions (divide by zero, overflow etc), are not supported. These things are rarely needed, and keeping them out simplifies the virtual machine. This might change in the future, as the instruction set evolves.

### The registers

Floating point instructions that perform operations solely on registers don't care if the precision is single or double.
They just use the full internal precision.

Only when loading or storing floating point variable you need to specify if it's single or double precision.

### Basic instructions

Instruction                     |  Meaning
------------------------------|-------------------
`fadd fdst, fop1, fop2`   | Addition
`fsub fdst, fop1, fop2`   | Subtraction
`fmul fdst, fop1, fop2`   | Multiplication
`fdiv fdst, fop1, fop2`    | Division
`fpow fdst, fop1, fop2`  | Raise to power.  `fop1` raised to the power `fop2`
`fmod fdst, fop1, fop2` | Floating point remainder of `fop1` divided by `fop2`
--                                  |
`ffix rdst, fsrc`               | Truncates a floating point value to an integer value
`fflt fdst, rsrc`                | Converts a integer value to a floating point value
`fmov fdst, fsrc`            | Copy a floating point register to another
`fmvn fdst, fsrc`            | Copy negated value. `fdst = - fsrc`
`fabs fdst, fsrc`             | Absolute value
`frnd fdst, fsrc`             | Rounds to the nearest integral value, with halfway cases rounded away from zero
`fsqt fdst, fsrc`              | Square root
--                                  |
*EXPERIMENTAL*             | These instructions allow moving exact bit values of a floating point register to and from integer registers. They might be removed.
`fmsr fdst, rsrc`                   | Move an integer register to a floating point, as-is, without any conversion.
`fmdr fdst, rsrcHi:rsrcLow`  | Move an integer register pair (64 bits) to a floating point, as-is, without any conversion.
`fmrs rdst, fsrc`                   | Move floating point register to an integer register without any conversion
`fmrd rdstHi:rdstLow, fsrc`  | Move a floating point register to an integer register pair (64 bits).


### Trigonometric and logarithmic

Angle values are in radians

Instruction           | Meaning
----------------------|------------------------------------------------
`flog fdst, fsrc`     | Base-10 logarithm
`flgn fdst, fsrc`     | Base `e` logarithm (Natural logarithm)
`fexp fdst, fsrc`    | Base `e` exponential. `fdst = e^fsrc`
`fsin fdst, fsrc`     | Sine of an angle
`fcos fdst, fsrc`    | Cosine of an agle
`ftan fdst, fsrc`    | Tangent of an angle
`fasn fdst, fsrc`   | Arc sine
`facs fdst, fsrc`   | Arc cosine
`fatn fdst, fsrc`    | Arc tangent

### Loading / Storing

Instruction                   | Meaning
----------------------------|-----------------
`fstrs [address], fsrc`  | Store a single precision float
`fstrd [address], fsrc`  | Store a double precision float
`fldrs fdst, [address]`  | Load a single precision float
`fldrd fdst, [address]`  | Load a double precision float

### Pushing / popping

Similar to the Multiple load/store for integer registers, there are instructions to load/store multiple floating point registers, with a couple of variations.

For simplicity, only two variations are documented here, to push and pop from the stack.

Instruction                 | Meaning
---------------------------|-------------------------
`fpush {register list}`  | Push a list of floating point registers to the stack
`fpop {register list}`   | Pop a list of floating point registers from the stack

As with the integer instructions `push`/`pop`, these are not the recommended way to push function parameters to the stack.
For that use `fstr` instruction

### Comparison

Comparing float point values is done in a similar way to integer values.

Instruction            | Meaning
-----------------------|-----------------
`fcmp fop1, fop2` |  Compare two floating point registers, and set the `N`,`Z`,`C` and `V` flags

After a `fcmp` instruction, the usual branching instructions can be used.

Examples

    fcmp f0,f1  ; Compare f0 against f1
    bgt someLocation ; Jump to *someLocation* if f0>f1

**Remarks**

Only the signed version of the branching conditions make sense when dealing with floating point comparisons, which are:

Suffix | Meaning
--------|------------------
`eq`  | Equal
`ne`  | Not equal
`lt`    | Less than
`le`  | Less or equal
`ge`  | Greater or equal
`gt`  | Greater than


## Advanced instructions

The following instructions allow interaction with the hardware or perform very system specific operations, such has context switching.

Some of these instructions are privileged instructions, and can only be executed while in Supervisor mode.
Trying to execute them in User mode will cause an `Illegal Instruction` exception.

Detailed explanation for each function (where necessary) can be found further down, or in the [[Hardware]] page.

Instruction          | Privileged | Meaning
---------------------|--------------|-----------
`dbgbrk`             | No   | Causes a debug break. If no debugger is attached, it does nothing
`nextirq rbusid`  | Yes  | Gets the next IRQ from the IRQ queue. `rbusid` allows filtering per device if required.
`rdtsc rdstHi:rdstLow` | No  | Gets the number of cpu cycles since the last boot into the specified register pair (64 bits)
`hwi`  |  Yes | Performs an hardware interrupt. Used to interact with the hardware devices
`swi`  |  No   | Performance a software interrupt (aka System Call)
`hlt`   |  Yes  | Puts the cpu to sleep, stopping instruction execution, until an IRQ happens
`ctxswitch [rctx]` | Yes | Changes execution context (see [[Context Switching]])
`cmpxchg [raddr], rkey, rval` | No | Performs a [compare and swap](http://en.wikipedia.org/wiki/Compare-and-swap) operation
`mrs rdst` | No  | Copies the flags register into the specified register
`msr rsrc` | See below  | Sets the flags register with the specified register

* The `msr` instruction can be execute in User mode, but only the condition bits will be copied. The other bits will be ignored. In Supervisor mode, it will set all bits.
