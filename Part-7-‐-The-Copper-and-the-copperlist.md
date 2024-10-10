## Introduction

The **Copper** is a coprocessor that is used to control the Amiga's graphics subsystem. It is able to modify the graphics processor registers even at each scan line of the screen. In this way it is possible to mix multiple video modes on the same screen and display more colors than the video mode allows.

Copper fetches instructions from RAM via DMA channels and can therefore operate independently from the CPU.
Below we will look at the two most used Copper instructions.

## Move Instruction

This instruction moves a constant numeric value into a custom chip register.
All instructions consist of two consecutive words.

The Move instruction has the following format:

| First word  |         | Second word |          |
|----------|------------|------|------|
| Bit pos. | Description | Bit pos. | Description |
| 0        | always set to 0 | 0-15 | value to be inserted into the register |
| 1-8      | address of the destination register | | |
| 9-15     | unused, always set to 0 | | |


An example of a MOVE instruction is the following, which moves the value $fff to register $180, COLOR0:

`dc.w $0180,$0fff`

Basically it sets the first color of the palette to white.

## Wait Instruction

This instruction causes Copper to wait until the raster reaches a given position.

The Wait instruction has the following format:

|First word|                     | Second word |          |
|----------|---------------------|----------|------|
| Bit pos. | Description         | Bit pos. | Description     |
| 0        | always set to 1     | 0        | always set to 0 |
| 1-7      | horizontal position | 1-7      | mask used for enabling horizontal comparison |
| 8-15     | vertical position   | 8-14     | mask used for enabling vertical comparison   |
|          |                     | 15       | generally set to 1                           |

An example is the following, which waits the line $40:

`dc.w $4001,$fffe`

The following statement is used to terminate a Copper program:

`dc.w $ffff,$fffe`

It tells Copper to wait for a position that doesn't exist, so Copper waits until the next vblank. In fact the horizontal position $FF is not reachable from the raster.


## The Copperlist

A set of instructions for Copper is commonly called a "**Copperlist**".
After writing a copperlist, you need to tell Copper its address. The COP1LC ($dff080) register tells Copper the address of the copperlist. There is also a second COP2LC ($dff084) register that allows you to use a second copperlist, but we will not use it.

After loading the address of the copperlist into the COP1LC register, it is necessary to tell Copper to place its program counter at the beginning of the copperlist. This is done by writing any value into the COPJMP1 register ($dff088). In fact, this is a strobe register.
In this way, at each vertical blank, Copper will execute the copperlist.

Now let's try to write a very simple copperlist example, which colors the background half blue and half black.

We start with a MOVE statement that loads the color blue into the COLOR0 register, which is used for the background.
Then we need to use a WAIT statement to wait for line 150.
At this point we use another MOVE to change the COLOR0 color of the background to black.
We end the program with the WAIT statement to terminate.

The complete copperlist is as follows:

```m68k
copperlist:
             dc.w $0100,$0200  ; set the lowres video mode using BPLCON0 register ($dff100)
             dc.w $0180,$000f  ; puts blue value into COLOR0 register
             dc.w $9601,$fffe  ; WAIT line 150 ($96)
             dc.w $0180,$0000  ; puts black value into COLOR0 register
             dc.w $ffff,$fffe  ; END of copperlist
```

Note that the first instruction enables the low resolution 320x256 video mode. This will be explained later.

The copperlist must be stored in the Amiga's CHIP memory, the only one Copper can access.
To do this, you need to use the VASM SECTION directive. The syntax is as follows:

`SECTION <name>,<type>`

where:

`<name>` is the name you want to give to the section

`<type>` indicates the type of memory section:

DATA_C indicates chip memory segment

CODE indicates memory segment for code allocated in FAST RAM if it is available, otherwise in CHIP RAM.

In this case we will use the following syntax to allocate a chip memory segment for the copperlist:

`SECTION copper_segment,DATA_C`

This directive should be placed before the copperlist.

Now let's see the code needed to tell Copper where the copperlist is located and to position it at its beginning.

```m68k
move.l #copperlist,$dff080 ; insert the address of our copperlist in COP1LC
move.w          d0,$dff088 ; write any value (the content of d0 in this case) in COP1JMP to place the Copper PC at the beginning of our copperlist
```


## Save and restore the system copperlist 

Before modifying the COP1LC register, we need to save the address of the system copperlist, so that it can be restored when our program exits.

To get the address of the system copperlist, you just need to know the base address of graphics.library. The address of the system copperlist is at offset $26. This address should be saved in a variable, for example old_cop. Here is an example code:

```m68k
move.l gfx_base,a6
move.l $26(a6),old_cop

old_cop dc.l 0
```
In [Part 5](https://github.com/stefanocoppi/amiga_game_prog/wiki/Part-5-:-Take-control-of-the-Amiga-hardware) of this tutorial, we saw how to open the graphics.library and get its base address, storing it in a variable.

At the end of our program, we will have to restore the system copperlist, by loading the contents of the old_cop variable into the COP1LC register and resetting the Copper PC, by writing to COP1JMP.

```m68k
lea    $dff000,a5
move.l old_cop,COP1LC(a5)
move.w #0,COP1JMP(a5)

```

The complete source code for this tutorial is available [here](https://github.com/stefanocoppi/amiga_game_prog/tree/master/src/part7).

The output of this tutorial example is the following:

![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/part7_output.png)