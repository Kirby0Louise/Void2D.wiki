# Introduction

FrameFX is Void2D's powerful frame-buffer effect and post processing engine.  FrameFX enables you to create beautiful, dynamic effects on your rendered image before sending it out to the screen.  On top of that, it is implemented using an assembly-like language that allows for precise control over each and every pixel in however you want.

Please note that FrameFX is currently still under heavy construction and that not all features may be present or functional.  You can view the documentation for each revision of the language using the sidebar and match it to the version of FrameFX your implementation of Void2D uses (see the comments at the top of the file to know what version you have).

# Using FrameFX

To use FrameFX in your game, you will need to load its compiled FrameFX shader (.v2s) into memory at startup.  This is done by calling `FrameFX.registerShader` and passing the path to the compiled shader, as well as a string you want to use as an unique identifier.  Then during the game loop when you wish to enable FrameFX, call `FrameFX.setShader` and pass it the string of the unique identifier of the desired shader.  To disable FrameFX, you can call the method with an empty string.  Note that the shader will stay enabled until it is either turned off or another shader replaces it.

# Writing FrameFX Shaders

It is strongly recommended that developers have at least a basic understanding of assembly language programming before  they attempt to write FrameFX shaders.  For those without the knowledge, the SNES and Genesis are great places to start.

Download [TranslationMagic](https://github.com/Kirby0Louise/TranslationMagic), open it and create a new shader.  From there you can use the reference guide below to code your desired shader.  When you are finished, save your work and then compile it.  Move the compiled .v2s file to where you want it.

# FrameFX Documentation
[v1.0](https://github.com/Kirby0Louise/Void2D/wiki/FrameFX-Documentation-v1.0)