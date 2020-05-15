# CPU0 - APCPU 32

[[TOC]]

The Cpu itself is considered an hardware device attached to the computer, and all the Cpu interrupts such as Abort, DivideByZero, etc, use the same interrupt handler, with the exception that Cpu interrupts cannot be disabled and are not queued. They are triggered immediately.

The following device functions are available:

## Functions

### Function 0 - Retrieve RAM amount

Register | Meaning
-----------|----------------
**Input**|
`ip`        | Bus and function
**Output** |
`ip`        | Error code
`r0`        | RAM amount in bytes

### Function 1 - Retrieve IRQ queue size

Register | Meaning
-----------|----------------
**Input**|
`ip`        | Bus and function
**Output** |
`ip`         | Error code
`r0`        | Number of interrupts in the IRQ queue

### Function 2 - Set the MMU table address

Register | Meaning
-----------|----------------
**Input**|
`ip`        | Bus and function
`r0`        | MMU Table address. Look at [[MMU]] for details.
**Output** |
`ip`        | Error code

## Interrupts

### Reason 0 - ABORT

Occurs whenever there is an attempt to read,write, or execute an invalid address.

Register  | Value meaning
------------|---------------------------
`lr` | Interrupted context
`ip`| Bus and Reason
`r0` | Address the context was trying to use, that caused the interrupt
`r1` | Access type (0: Execute, 1:Write, 2:Read)

### Reason 1 - DIVIDE BY ZERO

The was an attempt to divide by zero

Register  | Value meaning
------------|---------------------------
`lr` | Interrupted context
`ip`| Bus and Reason
`r0`,`r1`,`r2`,`r3` | 0

### Reason 2 - UNDEFINED INSTRUCTION

Occurs whenever there is an attempt to execute some undefined instruction.
This can happen whenever the PC register is pointed to an address which is not valid code. Normally means something is corrupted.

Register  | Value meaning
------------|---------------------------
`lr` | Interrupted context
`ip`| Bus and Reason
`r0`,`r1`,`r2`,`r3` | 0

### Reason 3 - ILLEGAL INSTRUCTION

Occurs when the executing context is running in User Mode and tries to execute a privileged instruction. For a list of privileged instructions, refer to [[Instruction set]]

Register  | Value meaning
------------|---------------------------
`lr` | Interrupted context
`ip`| Bus and Reason
`r0`,`r1`,`r2`,`r3` | 0

### Reason 4 - SWI (System Call)

Occurs when the executing context uses the `swi` instruction. This is used to allow an application to communicate with the Kernel. See [http://en.wikipedia.org/wiki/System_call](http://en.wikipedia.org/wiki/System_call)

The executing context can send parameters to the Kernel by setting his registers, and using the `swi` instruction. 
The SWI interrupt handler can then through the `lr` register (which has the interrupted context) inspect the registers of application to perform whatever action the application requested. The kernel can then pass return values back to the application by changing the application's registers.

Register  | Value meaning
------------|---------------------------
`lr` | Interrupted context
`ip`| Bus and Reason
`r0`,`r1`,`r2`,`r3` | 0