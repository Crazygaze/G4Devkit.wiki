# KYB0 - Keyboard

[TOC]

# Overview

The keyboard can be used in IRQ or polling mode.

It has an internal buffer of 32 events. An event contains the event type and key code.

Event Type | Meaning
---------------|-------------
1                 | Key pressed
2                 | Key released
3                 | Key typed

The following key codes are available:

Code | Meaning
--------|-------------
0x01  | Backspace
0x02  | Return (Enter)
0x03  | Insert
0x04  | Delete
0x05  | Up
0x06  | Down
0x07  | Left
0x08  | Right
0x09  | Shift
0x0A  | Control
0x0B  | Tab
0x20-0x7E | ASCII characters. See [Ascii Table](http://www.asciitable.com/)


Pressed/Released events are only available for some of the key codes:

    :::text
    0x1 to 0xB (All non ascii key codes)
    0x30 (character 0) to 0x39 (character 9)
    0x41 (character A) to 0x5A (character Z)

## Functions

### Function 0 - Clear buffer

Clears the internal keyboard buffer

Register | Meaning
-----------|----------------
**Input**|
`ip`        | Bus and function
**Output** |
`ip`        | Error code

### Function 1 - Get next character in the buffer

Register | Meaning
-----------|----------------
**Input**|
`ip`        | Bus and function
**Output** |
`ip` | Error code
`r0` | 0 if the buffer is empty, or the event type
`r1` | Key code

### Function 2 - Get key state

This checks if the give key is pressed or not. Note that not all key codes can be checked for pressed .

Register | Meaning
-----------|----------------
**Input**|
`ip`        | Bus and function
`r0`       | Key code to check, or 0 to check if any keys at all are pressed
**Output** |
`ip` | Error code
`r0` | 0 - Not pressed, 1 - Pressed

### Function 3 - Enable/Disable IRQ mode

Register | Meaning
-----------|----------------
**Input**|
`ip`        | Bus and function
`r0`       | 0 - IRQ mode disabled. 1 - IRQ mode enabled
**Output** |
`ip` | Error code

## Interrupts

### Reason 0 - Event available

If IRQ mode is enabled, this interrupt is generated every time there is a new event in the keyboard buffer.
The interrupt itself doesn't provide any details about the event. The programmer needs to explicitly retrieve the event from the queue.
Also, due to the way keyboard events can be retrieved explicitly, it is possible that there are actually no keyboard events available when you get this interrupt, so make sure you account for that.

Once servicing this interrupt, you should retrieve all the events until the buffer is empty, to improve performance.

Register  | Value meaning
------------|---------------------------
`lr` | Interrupted context
`ip`| Bus and Reason

