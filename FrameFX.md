# Introduction

FrameFX is Void2D's powerful frame-buffer effect and post processing engine.  FrameFX enables you to create beautiful, dynamic effects on your rendered image before sending it out to the screen.  On top of that, it is implemented using an assembly-like language that allows for precise control over each and every pixel in however you want.

# Using FrameFX

To use FrameFX in your game, you will need to load its compiled FrameFX shader (.v2s) into memory at startup.  This is done by calling `FrameFX.registerShader` and passing the path to the compiled shader, as well as a string you want to use as an unique identifier.  Then during the game loop when you wish to enable FrameFX, call `FrameFX.setShader` and pass it the string of the unique identifier of the desired shader.  To disable FrameFX, you can call the method with an empty string.  Note that the shader will stay enabled until it is either turned off or another shader replaces it.

# Writing FrameFX Shaders

It is strongly recommended that developers have at least a basic understanding of assembly language programming before  they attempt to write FrameFX shaders.  For those without the knowledge, the SNES and Genesis are great places to start.

Download [TranslationMagic](https://github.com/Kirby0Louise/TranslationMagic), open it and create a new shader.  From there you can use the reference guide below to code your desired shader.  When you are finished, save your work and then compile it.  Move the compiled .v2s file to where you want it.

# FrameFX Registers, Flags and Misc v1.0

#### Address Registers - A0, A1, A2, A3, A4, A5, A6, A7
#### Data Registers - D0, D1, D2, D3. D4, D5. D6, D7

# FrameFX Opcode Table v1.0

Mnemonic | Hex | Length | Syntax | Details
--- | --- | --- | --- | ---
ADD | $01 | 6 | ADD address, register | Adds the value at the address specified to the target register
ADDI | $02 | 6 | ADDI value, register | Adds the value specified to the target register
ADDR | $03 | 3 | ADDR register, register | Adds the register specified to the target register
SUB | $04 | 6 | SUB address, register | Subtracts the value at the address specified from the target register
SUBI | $05 | 6 | SUBI value, register | Subtracts the value specified from the target register
SUBI | $06 | 3 | SUBR register, register | Subtracts the register specified from the target register
MUL | $07 | 6 | MUL address, register | Multiplies the value at the address specified to the target register
MULI | $08 | 6 | MULI value, register | Multiplies the value specified to the target register
MULR | $09 | 3 | MULR register, register | Multiplies the register specified to the target register
DIV | $0A | 6 | DIV address, register | Divides the register specified by the value at the address specified
DIVI | $0B | 6 | DIVI value, register | Divides the register specified by the value specified
DIVR | $0C | 3 | DIVR value, register | Divides the register specified by the register specified
AND | $0D | 6 | AND address, register | Logical ANDs the value at the address specified to the target register
ANDI | $0E | 6 | ANDI value, register | Logical ANDs the value specified to the target register
ANDR | $0F | 3 | ANDR register, register | Logical ANDs the register specified to the target register
NOT | $10 | 5 | NOT address | Inverts the contents of the specified address
NOTR | $11 | 2 | NOTR register | Inverts the contents of the specified register
OR | $12 | 6 | OR address, register | Logical ORs the value at the address specified to the target register
ORI | $13 | 6 | ORI value, register | Logical ORs the value specified to the target register
ORR | $14 | 3 | ORR register, register | Logical ORs the register specified to the target register
XOR | $15 | 6 | XOR address, register | Logical XORs the value at the address specified to the target register
XORI | $16 | 6 | XORI value, register | Logical XORs the value specified to the target register
XORR | $17 | 3 | XORR register, register | Logical XORs the register specified to the target register
MOV | $18 | 6 | MOV address, register | Copies the value at the address specified to the target register
MOVI | $19 | 6 | MOVI value, register | Copies the value specified to the target register
MOVR | $1A | 3 | MOVR register, register | Copies the register specified to the target register
LSL | $1B | 6 | LSL address, amount | Logically shifts left the value at the address specified by the amount specified places
LSLR | $1C | 3 | LSL register, amount | Logically shifts left the register specified by the amount specified places
LSR | $1D | 6 | LSR address, amount | Logically shifts right the value at the address specified by the amount specified places
LSRR | $1E | 3 | LSRR register, amount | Logically shifts right the register specified by the amount specified places
ROL | $1F | 6 | ROL address, amount | Rotates left the value at the specified address by the amount specified places
ROLR | $20 | 3 | ROLR register, amount | Rotates left the register specified by the amount specified places
ROR | $21 | 6 | ROR address, amount | Rotates right the value at the specified address by the amount specified places
RORR | $22 | 3 | RORR register, amount | Rotates right the register specified by the amount specified places