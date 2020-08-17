# Introduction

Void2D is designed from the ground up to take full advantage of the hardware it is running on to provide maximum performance and minimal limitations to game developers.  One of the ways that this is achieved is by making sure that each CPU core and thread are always working on a task if possible.  This is known as "multi-threading", and has been shown to provide huge improvements to engines that properly utilize it.

# The Problem

While multi-threading is a fantastic way to increase performance, it's not without downsides.  The two main challenges to using multi-threading in a game engine are

* Difficulty of programming for multiple threads
* Ensuring that [race conditions](https://en.wikipedia.org/wiki/Race_condition) do not interfere with code the developer wants to always run in a deterministic manner

After thinking long on how to address this issue, I created the "Explicit Single-Threading" (E1T) system as an effective way to address these two concerns while still maintaining maximum possible performance.

# How E1T Works

When Void2D goes to run the game logic loop, it will schedule each object sequentially to the thread management class (`Ostwind`).  By default, object logic updates will be evenly distributed among all available cores and their threads of the system.  Logic updates will be free to run as fast as they want without any regard to synchronization.  These threads will also be free to update the GPU pipeline as they please (however it is STRONGLY recommended that you use the built in GPU pipeline updater methods even if you are using Void2D Low Level as these methods ensure that the pipeline remains in correct render order).

This all changes when you invoke E1T.  By marking an object as E1T, you cause Void2D to do two things -
* Wait to schedule the E1T marked object until all currently executing object logic updates have finished
* Wait to schedule object updates for objects after the E1T marked object until said object has completed its logic update