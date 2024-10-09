## Introduction

The **Copper** is a coprocessor that is used to control the Amiga's graphics subsystem. It is able to modify the graphics processor registers even at each scan line of the screen. In this way it is possible to mix multiple video modes on the same screen and display more colors than the video mode allows.

Copper fetches instructions from RAM via DMA channels and can therefore operate independently from the CPU.

## Move Instruction

This instruction moves a constant numeric value into a custom chip register.
All instructions consist of two consecutive words.
The first word has the following format:

* bit 0 always set to 0
* bits 1-8 address of the destination register
* bits 9-15 unused, always set to 0

The second word has the following format:
* bit 0-15 value to be inserted into the register

An example of a MOVE instruction is the following, which moves the value $fff to register $180, COLOR0:

`dc.w $0180,$0fff`

Basically it sets the color0 of the palette to white.

## Wait Instruction

This instruction causes Copper to wait until the raster reaches a given position.
The first word has the following format:
* bit 0 always set to 1
* bits 1-7 horizontal position
* bits 8-15 vertical position 

The second word has the following format:
* bit 0 always set to 0
* bits 1-7 mask used for enabling horizontal comparison
* bits 8-14 mask used for enabling vertical comparison
* bit 15 generally set to 1

An example is the following, which waits the line $40:

`dc.w $4001,$fffe`

The following statement is used to terminate a Copper program:

`dc.w $ffff,$fffe`

It tells Copper to wait for a position that doesn't exist, so Copper waits until the next vblank.


## Registri
## Avviare la copperlist
## Salvare e ripristinare la copperlist di sistema 
