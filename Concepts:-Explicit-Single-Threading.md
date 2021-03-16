# Introduction

Void2D is designed from the ground up to take full advantage of the hardware it is running on to provide maximum performance and minimal limitations to game developers.  One of the ways that this is achieved is by making sure that each CPU core and thread are always working on a task if possible.  This is known as "multi-threading", and has been shown to provide huge improvements to engines that properly utilize it.

# The Problem

While multi-threading is a fantastic way to increase performance, it's not without downsides.  The two main challenges to using multi-threading in a game engine are

* Difficulty of programming for multiple threads
* Ensuring that [race conditions](https://en.wikipedia.org/wiki/Race_condition) do not interfere with code the developer wants to always run in a deterministic manner

After thinking long on how to address this issue, I created the "Explicit Single-Threading" (E1T) system as an effective way to address these two concerns while still maintaining maximum possible performance.

# How E1T Works

The master object list in Void2D acts as a FIFO (First In, First Out) queue and is managed by the `Ostwind` class.  CPU threads run in parallel to freely grab objects from the queue and process them in parallel.  After logic processing on all objects is complete, the threads will transition to being used to do multi-threaded rendering with the GPU.


This all changes when you invoke E1T.  By marking an object as E1T, you cause Void2D to do two things -
* Wait to do logic updates for the E1T marked object until all currently executing object logic updates have finished
* Cause all other threads to wait on any further object logic updates for objects after the E1T marked object until the E1T marked object has completed its logic processing

This means that effectively Void2D has no main thread outside of the thread that "kickstarts" the logic/graphics update subs