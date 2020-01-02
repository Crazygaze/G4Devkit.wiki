# CLK0 - Clock

[TOC]

This device performs function related to time and timers.

The use of timers allow the implementation of [preemptive multitasking](http://en.wikipedia.org/wiki/Preemption_%28computing%29)

There are 8 timers available (0 to  7)  that count down to zero. Once they reach 0, then can trigger an Interrupt and restart if required.

## Functions

### Function 0 - Read time since boot

Register | Meaning
-----------|----------------
**Input**|
`ip`        | Bus and function
**Output** |
`ip`        | Error code
`r0`        | Milliseconds since boot (lower 32 bits)
`r1`        | Milliseconds since boot (higher 32 bits)
`f0`        | Seconds since boot (sometimes it's easier just to use a floating point value)

### Function 1 - Read countdown timer

Register | Meaning
-----------|----------------
**Input**|
`ip`        | Bus and function
`r0`       | Timer to check
**Output** |
`ip`        | Error code
`r0`        | Milliseconds left in the countdown

### Function 2 - Set countdown timer

Register | Meaning
-----------|----------------
**Input**|
`ip`        | Bus and function
`r0`       | Timer to set and option flags (*see bellow*)
`r1`       | Milliseconds countdown
**Output** |
`ip`        | Error code

On input, `r0` should specify the timer and any option flags.

* Bit 31
    * 0 - Don't auto reset (a one shot timer)
    * 1 - Auto reset
* Bit 30
    * 0 - No Interrupt generated when the countdown reaches 0
    * 1 - Interrupt generated when the countdown reaches 0
* Bits 2..0
    * Timer to set

## Interrupts

### Reason 0 - Timer(s) reached countdown

Register  | Value meaning
------------|---------------------------
`lr` | Interrupted context
`ip`| Bus and Reason
`r0` | Timers that reached countdown (1 bit per timer)

`r0` Tells what timer or timers finished the countdown. Bit 0 for timer 0, bit 1 for timer 1, etc, up to bit 7 for timer 7.

