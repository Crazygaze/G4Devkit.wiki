# NIC0 - Network Card

[TOC]

## Overview

**WARNING** Some of features are not tested yet, and as such, there might be bugs. As I create samples to test all the features, any bugs will be fixed.

This device allows sending and receiving packets of data to/from other machines.

Every machine as a network ID that can be specified when we want to send data to that machine.
When receiving data, the sender's network ID is also available.

The device has 2 internal buffers. 1 for sending and another for reading. Send or receive packets can have any size, as long as they fit in the respective buffer.

## Functions

### Available errors

Error Code | Meaning
---------------|------------------
0x1            | Buffer is either full or empty, depending on the context

### Function 0 - Get information

Retrieves some information about the card

Register | Meaning
-----------|----------------
**Input**|
`ip`       | Bus and function
**Output** |
`ip`       | Error code
`r0`       | Card Network ID

### Function 1 - Buffer outgoing packet

Queues a packet in the outgoing buffer.

There needs to be available free space in the outgoing buffer for the specified packet *plus 6 bytes*. Those extra bytes are added internally as the packet header.

Register | Meaning
-----------|----------------
**Input**|
`ip`        | Bus and function
`r0`        | Destination Network ID
`r1`        | Address of the packet data
`r2`        | Packet data size (in bytes)
**Output** |
`ip`        | Error code

### Function 2 - Retrieve incoming packet

Retrieves a packet from the incoming buffer.

Register | Meaning
-----------|----------------
**Input**|
`ip`       | Bus and function
`r0`       | Address to write the packet to.
`r1`       | Size of the provided buffer
**Output** |
`ip`       | Error code
`r0`       | Network ID of the source
`r1`       | Size of the packet (in bytes)

`r0` and `r1` specify the buffer (and its size) where to write the packet.
The buffer should be big enough for any packets you want to receive. If the buffer is not big enough for the incoming packet, the packet will be truncated to fit, and thus the full packet will be lost.

You can detect this situation by inspecting the value returned in `r1`.
If the value returned in `r1` is higher than the provided buffer size, then the packet was truncated.

### Function 3 - Query buffers state

Register | Meaning
-----------|----------------
**Input**|
`ip`       | Bus and function
**Output** |
`ip`       | Error code
`r0`       | Outgoing buffer maximum size (in bytes)
`r1`       | Outgoing buffer used size (in bytes)
`r2`       | Incoming buffer maximum size (in bytes)
`r3`       | Incoming buffer used size (in bytes)

### Function 4 - Query global stats

Register | Meaning
-----------|----------------
**Input**|
`ip`       | Bus and function
**Output** |
`ip`       | Error code
`r0`       | Total bytes sent
`r1`       | Total bytes received
`r2`       | Total outgoing packets dropped
`r3`       | Total incoming packets dropped

## Interrupts

### Reason 0

This interrupt is generated when the last packet is sent (and the outgoing buffer turns empty), and when a packet is received.

Register  | Value meaning
------------|---------------------------
`lr` | Interrupted context
`ip`| Bus and Reason
