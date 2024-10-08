When writing code in a low-level language like Assembly, it is essential to be able to run the program step-by-step to see the state of the registers and memory and check that it is working as desired. To do this, it would be possible to start the execution step by step from the beginning of the program, but it is more convenient to be able to interrupt the execution at a specific point in the source code. This point of interruption of the execution at a given line of code is called "**Breakpoint**".

Using the Amiga Assembly extension for Visual Studio Code, inserting a breakpoint is very simple: just left-click the point immediately to the left of the line number. A red dot will appear to confirm the breakpoint insertion, as shown in the figure below.

If the line number is not shown, you can enable it by going to the File > Preferences > Settings menu. In the search settings box of the settings screen, type: "line number".
The option: "Editor: Line Numbers" will appear and should be set to "on".

![Inserting a breakpoint in VS Code](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/breakpoint.png)

To start the execution of the program in debug mode, press F5 or select the menu Run > Start Debugging. The execution of the program will stop at the first breakpoint and the code line will be highlighted in yellow, as shown in the following picture. In the left pane of the screen, from top to bottom, are shown: the CPU registers, the variable watch, the call stack and the disassembled memory. The "watch" area allows you to add variables whose value you want to display. The call stack shows the sequence of subroutine calls. While the disassembled memory shows the machine code corresponding to the Assembly instructions.

At the top of the screen is a bar with buttons that control program execution. To continue program execution to the next instruction, press the "Step Over" key or F10. To continue program execution to the next breakpoint, press the "Continue" key or F5. To enter subroutine execution, press the "Step into" key or F11. To exit subroutine execution and return to the caller, press the "Step out" key or Shift+F11. To stop debugging, press the "Stop" key or Shift+F5. To restart program execution, press the "Restart" key or Ctrl+Shift+F5.

![](https://github.com/stefanocoppi/amiga_game_prog/blob/master/tutorials/images/debugging.png)