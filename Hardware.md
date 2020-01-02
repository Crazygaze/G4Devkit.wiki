[TOC]

# Introduction

The sample `basics/deviceenum` shows how to enumerate all devices attached to a computer.

By default every computer has only the essential hardware devices such as the cpu itself, clock, screen,etc, but up to 128 devices can be attached to a computer.

Every device has its own bus, which the programmer refers to when programming the device.
The default devices have fixed bus numbers

Bus  | Device
------|-------------
0     | Cpu
1     | Timers
2     | Screen
3     | Keyboard
4     | Network card 
5     | Disk Controller

The various hardware devices attached to the computer can be programmed by first setting `ip` to the desired bus and device function, other registers to device specific values, and then calling the 'hwi` instruction.

Although to program each device you must refer to that device's technical documentation, the architecture imposes a couple of common things across all devices, to present a unified way of dealing with enumeration, errors, or features planned for the future such as power management and plug&play.
This is one of the reasons the Cpu itself is considered just as another attached device.

# Interrupts

Interrupts are handled in a similar way for all devices, even for the Cpu, with the exception that Cpu interrupts cannot be disabled are triggered immediately.

* Whenever an interrupt occurs, the following happens (in this order)
    1. Execution changes to the Interrupt Context. In other words, the `CTX` register is set to 0x8
    2. Some registers are set:
        1. `lr` is set to the interrupted context
            * This allows resuming the interrupted context, if applicable
        2. `ip` is set to the bus and reason that caused the interrupt
            * This allows forwarding the interrupt to the specific driver. The value in this register is set as `(Bus << 24) | Reason`
        3. `r0`,`r1`,`r2`,`r3` are set  to values dependent on the interrupt type

# Device functions

As mentioned above, prior to calling `hwi`, registers must be set in order to program the desired device.
Every device has a list of functions it can perform with hwi calls, which are specific to the device.

Device function numbers with the top bit set (0x80000000 | number) are common to all devices (aka *Generic Device Functions*)

The device bus and function number are specified in the `ip` register, like in the following pseudo code:

* `ipregister = (Bus << 24) | FunctionNumber`

Before calling `hwi`, you set registers depending on what you want to achieve.
After the `hwi` instruction, you can inspect the registers for any results.

Register   | Meaning
-------------|-----------
**Input**              |
`ip`                      | Bus and function.
`r0`,`r1`,`r2`,`r3` | Device function specific values
**Output**           |
`ip`                     | Error code (see bellow for details)
`r0`,`r1`,`r2`,`r3` | Device function specific values
 `f0`,`f1`,`f2`,`f3 ` | Device function specific values. Most devices won't use these.

# Error codes

Similar to function numbers, errors codes with the top bit set are reserved for Generic Device Errors, except for the "No error" error code.
The following generic device errors are available:

Value            | Meaning
-----------------|-----------------
0x00000000 | Success (No error)
0x80000001 | No device found at the specified bus
0x80000002 | The specific function number doesn't exist for the device
0x80000003 | A memory address passed to the device (for memory mapping) , is invalid

# Generic Device Functions

Generic device functions are valid for every device.

### Function 0x80000000 - Device information

Retrieves some device information such as ID, Version and Manufacturer

Register | Meaning
-----------|----------------
**Input**    |
`ip`            | Bus and function
**Output** |
`ip`            | Error code
`r0`           | Device ID (4 characters ID)
`r1`           | Device version
`r2`           | Manufacturer ID (4 characters ID)

### Function 0x80000001 - Device description

Retrieves a human friendly device name.

Register | Meaning
-----------|----------------
**Input**      |
`ip`              | Bus and function
**Output**   |
`ip`         | Error code
`r0`        | Part of the string
`r1`        | Part of the string
`r2`        | Part of the string
`r3`        | Part of the string

### Function 0x80000002 - Device UUID

Every device has a 128-bits UUID (Universally unique identifier), that identifies that particular physical device.
No other device, even of the same type has the same UUID.

Register | Meaning
-----------|----------------
**Input** |
`ip`        | Bus and function
**Output**   |
`ip`        | Error code
`r0`        | UUID
`r1`        | UUID
`r2`        | UUID
`r3`        | UUID
