[TOC]

# Special RAM addresses

The architecture reserves some portion of the RAM for special purposes such as the interrupt vector table and the default register set (see bellow).
That range of reserved memory has the following layout:

Address | Size          | Meaning
-----------|-------------------
0x0        |  8 bytes   | Interrupt vector table
0x8        |  196 bytes | Main register set (see bellow for an explanation)


Take a look at the `basics/helloworld` sample. It shows the bare minimum setup you need to show something on screen.

# The Register Set

In the APCPU architecture, the register set is located in RAM, and the special register `CTX` specifies the address of the register set.
This means that a register is internally just a pointer to a specific address.

This allows the architecture to perform fast context switching (Useful for a multitasking OS) by just changing the address of the register set. For a more detailed explanation on how to use this as an advanced feature to implement multitasking, see [[Context Switching]].

When the system boots or an interrupt happens, the `CTX` register will be automatically pointed to the fixed location 0x8 (right after the Interrupt Vector Table).
In other words, we can say that at address 0x8 we have the default register set. Unless the programmer explicitly uses the `ctxswitch` instruction to point `CTX` to another location, that is the only register set he will have.
Throughout the documentation, you might see this fixed location referenced as "Interrupt context", "Default context", "Main context". Whenever you see any of those names, consider it to be this fixed location register set.

From an execution point of view, **we can think of a register set as the execution context**.

# The Interrupt Vector Table

For an explanation of what an Interrupt is, check [http://en.wikipedia.org/wiki/Interrupt](http://en.wikipedia.org/wiki/Interrupt).

Like most architectures, the APCPU supports a few types of interrupts.

The interrupt vector table is a table of 2 pointers located at address 0x0, that specify how to handle interruots. It has the following layout:

The example `basics/interrupts` shows how to handle interrupts.

Address | Meaning
-----------|--------------------
0x0        | *Reset* interrupt handler address
0x4        | Handler for all other interrupts

* Every entry is the address of a function to use as the handler.

## RESET interrupt

Occurs only at boot, or when something is seriously wrong and causes the computer to reset

## All other interrupts

Anything other than a RESET interrupt is tied to a specific device.

Note that unlike other architectures, the CPU itself is just another device attached to the computer, and as such there are no dedicated interrupt handlers for Abort, Illegal Instruction, etc. Those still exist, but go through the same Interrupt handler.

# Boot

When the system boots, it assumes sensible defaults the programmer can use for small applications. A more advanced use allows tweaking most things.
A system boot automatically assigns memory mappings to devices that require so, and setups up a stack. The memory is set as such:

Address                 |
------------------------|-----------
RAM Top address |  [ Memory mapping for a device 1]
        ...                   |  [ Memory mapping for a device 2]
        ...                   |  ... 
        ...                   |  [ Memory mapping for a device N]
     Stack top          |   SP register will point to this address
                              |             *stack grows down*


Note that only devices that require memory mappings will given any memory.
So, if from all the devices a computer has, only the Screen device needs memory, and considering for example a machine with 64k of RAM, the default boot memory layout would look like this

Address (top to bottom) |
------------------------|-----------
[0xF060..0xFFFF]        |  [ Screen buffer] - 4000 bytes
     0xF060             |   SP register will point to this address
         ...            |             *stack grows down*
         ...            |             ...
[0x00CC ...]            |  Application code and data
[0x008-0x00CB]   | Default register set
[0x0000-0x0007]   | Interrupt vector table

In assembly, the minimum assembly code required to boot would be something like:

~~~
    .text
    .word _startup ; RESET interrupt handler. Where execution will start
    .word 0  ; Hardware Interrupt Handler
    .zero 196 ; registers (r0..pc), flags register, and floating point registers

    ; Function called when the machine boots
    public _startup
    _startup:
        ; startup code goes here....
~~~

Except for the Interrupt Vector Table and the Interrupt Context, most things can be tweaked at boot, if the default layout is not desired.

# Context switching

For a detailed explanation of what context switching is, [look here](http://en.wikipedia.org/wiki/Context_switch).

In short, context switching is how the illusion of multitasking is created with just one CPU.

In the APCPU architecture, context switching is done with the dedicated privileged instruction `ctxswitch`, in a way similar to some old architectures, as for example the [Texas Instruments TMS9900](http://en.wikipedia.org/wiki/Texas_Instruments_TMS9900) or the [Texas Instruments TI-990](https://en.wikipedia.org/wiki/TI-990)

This makes for extremely fast context switching, as no registers need to be saved.
In modern architectures, context switching this way is not common, but works well for a virtual machine with limited cpu power.

Take a look at the sample `basics/contextswitch` for an example.

