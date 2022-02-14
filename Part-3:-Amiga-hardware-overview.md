Since we want to program directly the Amiga hardware, we need to understand its architecture, which is shown in the following figure.

![amiga_architecture drawio](https://user-images.githubusercontent.com/4105671/153927737-fe4189a6-a574-49b8-8ad4-91c5f370e429.png)


The CPU is based on Motorola 680x0 family. The original Amiga 500 was equipped with a 68000 running at 7 Mhz. The Amiga 1200 was equipped with a 68EC020 at 14 Mhz. The Amiga 4000 was equipped with a 68030 or 68040 at 25 Mhz. The 68000 CPU has 32 bit registers, while the data bus is 16 bits wide.  
Amiga was equipped with two types of RAM memory:
* FAST Ram: could be accessed only by the CPU
* CHIP Ram: could be accessed by the custom chips or the CPU

The strength of Amiga architecture were the custom chips: Agnus, Denise, Paula.  
Agnus contained the DMA controller, a coprocessor called "Copper" used to manage the registers of graphic chip, a coprocessor called "Blitter" used to transfer memory blocks.  
Denise provided the interface with the monitor.  
Paula provided four digital audio channels.  
Two CIA chips provided the input/output interfaces like joystick, serial, parallel ports.
