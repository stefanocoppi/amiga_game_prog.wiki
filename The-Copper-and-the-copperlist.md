## Introduction

The **Copper** is a coprocessor that is used to control the Amiga's graphics subsystem. It is able to modify the graphics processor registers even at each scan line of the screen. In this way it is possible to mix multiple video modes on the same screen and display more colors than the video mode allows.

Copper fetches instructions from RAM via DMA channels and can therefore operate independently from the CPU.

## Move Instruction

Questa istruzione sposta un valore numerico costante in un registro dei chip custom.
Tutte le istruzioni sono formate da due Word consecutive.
La prima word ha il seguente formato:
bit 0 sempre a 0
Bit 1-8 indirizzo del registro destinazione 
bit 9-15 inutilizzati, settati sempre a 0

La seconda word ha il seguente formato:
bit 0-15 valore da inserire nel registto

## Wait Instruction 
* Registri
* Avviare la copperlist
* Salvare e ripristinare la copperlist di sistema 
