# Introduction

Void2D is designed from the ground up to take full advantage of the hardware it is running on to provide maximum performance and minimal limitations to game developers.  One of the ways that this is achieved is by making sure that each CPU core and thread are always working on a task if possible.  This is known as "multi-threading", and has been shown to provide huge improvements to engines that properly utilize it.

# The Problem

While multi-threading is a fantastic way to increase performance, it's not without downsides.  The two main challenges to using multi-threading in a game engine are

* Difficulty of programming for multiple threads
* Ensuring that [race conditions](https://en.wikipedia.org/wiki/Race_condition) do not interfere with code the developer wants to always run in a deterministic manner

After thinking long on how to address this issue, I created "Explicit Single-Threading" as an effective way to address these two concerns while still maintaining maximum possible performance.