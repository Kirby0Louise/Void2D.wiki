# Introduction

Void2D uses a slightly different engine architecture than most conventional game engines.  The architecture is sort of like a virtual machine found in other languages such as Java's JVM.  However, Void2D does not compile CPU code to bytecode like Java does, rather it's more along the lines of a simulated GPU only.

Void2D does this by simulating an imaginary game console known as a "Void Machine".  A Void Machine can be thought of as a cross between an SNES, Genesis, Sega Saturn, N64 and Turing Machine.  It does not have defined specifications, but does has defined functionality provided by the hardware.

## The Parts of the Simulated Void Machine



### CPU

The CPU runs all of your code for your game.  It is not simulated and does not have it's own instruction architecture, rather it takes on the architecture of the system it is compiled for.

### GPU

The GPU is responsible for drawing all graphics (with one exception) and pushing the framebuffer out to the display.  The simulated GPU consists of two different sub-processors, GPU-S and GPU-B and a microcontroller. Void2D simulates the GPU using a virtual GPU command buffer.  See the GPU PAGE LINK HERE for more details.

### Memory

The Void Machine's memory has a unique layout to it.  It consists of several different parts, each with a specific purpose.  Void2D simulates this memory using objects. See the [Memory page](https://github.com/Kirby0Louise/Void2D/wiki/Memory) for more details.