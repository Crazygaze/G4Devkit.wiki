[TOC]

# MMU (Memory Management Unit)

## Overview

**Note**: The MMU is part of the CPU, and not an independent device (although this might change in the future). 

As the name suggests, a MMU controls memory accesses, allowing the implementation of memory protection and virtual memory. For a detailed explanation, check [https://en.wikipedia.org/wiki/Memory_management_unit](https://en.wikipedia.org/wiki/Memory_management_unit) . 
At the moment, to keep things reasonably simple, only memory protection is provided. No support for virtual memory exists.

Memory is divided in 1024 bytes blocks, called pages. 
Memory access permissions is specified per-page, and there are 3 kind of permissions available: 

* Read
    * Memory that you can read from
* Write
    * Memory that you can write to
* Execute
    * Memory that contains code is normally set as execute only

## The MMU table

Every memory write/read (or instruction execution) needs to be validated by the MMU, therefore allowing memory protection. 
This is done with a table that can be specified with a [[CPU0]] device function. 
The table is composed of 1 entry per memory page, and every entry has a size of 4 bytes (1 word). Therefore the total table size in bytes is NUM_PAGES*4. 
For example, considering the MMU page size is 1024 bytes (1KB). If you have 128KB RAM (128 pages), the MMU table size will be **512 bytes** (128 * 4)

**NOTE**: This table can be changed at run-time. Any changes to the table have immediate effect to the access permissions, so be careful to not lock yourself out completely. 

### MMU Table entry

Every entry specifies Read,Write, and Execute keys. For every memory operation (Read/Write/Execute), the keys of that page are compared against keys in the flags register, determining if the operation is valid.

The table entry format (split into bytes): 

    ?? RR WW XX
    |  |  |  !-- Execute key
    |  |  !----- Write key
    |  !-------- Read key
    !----------- Not used by the MMU. The code can use it for whatever it wants,
                 such as if the page is used or not (free memory).

Some key values are reserved and have special meaning. 

Value | Meaning
------|------------
0     | No restrictions to the page (Access granted independently of what keys are in the flags register)
1..255| Compared against the key in the flags register. If the same, access is granted.

For convenience, the programmer should reserve one key value for restricting all access, although this is not enforced.

The keys specified in the flags register follow a similar format: 

    .. RR WW XX
    |  |  |  !-- Execute key
    |  |  !----- Write key
    |  !-------- Read key
    !----------- The other cpu flags

Also, similar to the MMU table entry, some key values are reserved and have a special meaning. 

Value | Meaning
------|------------
0     | Full access. This effectively overrides the MMU table entries. Useful for a kernel, for example.
1..255| Compared against the key in the table entry. If the same, access is granted

## Example in a hypothetical multi-process OS

Consider these assumptions (defined by the OS programmer):

* Key 1 is reserved when running kernel code
* Key 2..254 is reserved for to identify running processes (you can consider this the process ID)
* Key 255 (0xFF) is reserved to specify pages that are completely restricted.

For simplicity, lets suppose we have only 4 pages of RAM, and we specify the following MMU table: 

    uint32_t mmu_table[4] = {
        0x00010101, // Page 0: Only the kernel can read,write,execute
        0x00FFFF00, // Page 1: Read/Write is not allowed at all. Any process can execute.
        0x000202FF, // Page 2: Process 2 can Read/Write. No execution allowed.
        0x00FFFFFF  // Page 3: No Read,Write, or Execution allowed.
    };

Remember that access checking is done by comparing against the keys in flags register, and each process has their own flags.

Some other things the OS does:

* The kernel itself is considered a process (although running in Supervisor mode)
* When booting, it sets the kernel Flags Register keys to "0x010101" (Read=1, Write=1, Execute=1)
    * The kernel itself changes its own flags register keys, to override the MMU whenever it needs to access new memory (e.g: create a new process)
* When the kernel creates a process, it sets that process's flags register with the respective process key

### What happens when running in the kernel context

The kernel runs in Supervisor mode. 

Since the kernel flags register has the keys 0x010101, it means even the kernel itself has memory restrictions. It will only be able to use pages that either have a key 0 (no restrictions) or key 1 (which are a match to the kernel key). The fact it's running in Supervisor mode has no direct impact on memory protection.

This is useful during development to help debug the kernel.
This is done by having the kernel remove its own restrictions in only the code it needs to access memory it should not be touched, and reapply those restrictions as soon as as possible. 

For example, most of the time the kernel runs with keys 0x010101. When it needs to allocate memory, create a new process, or change a process's memory, it temporarily changes it's own keys to 0x000000 to have full access.

To simplify things, you could have the kernel permanently running with keys 0x000000, and give the kernel complete access to all pages.

### What happens when running in a user process context

Say we are running in the context of the process with ID 2. 

When the kernel created this process, it set the process's flags register keys to 0x020202 . 

Since a user process runs in user mode, it can't change it's own flags register keys, and the memory it can read, write or execute was therefore determined by the kernel.