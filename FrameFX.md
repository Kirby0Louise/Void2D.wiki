# Introduction

FrameFX is Void2D's powerful frame-buffer effect and post processing engine.  FrameFX enables you to create beautiful, dynamic effects on your rendered image before sending it out to the screen.  On top of that, it is implemented using an assembly-like language that allows for precise control over each and every pixel in however you want.

Please note that FrameFX is currently still under heavy construction and that not all features may be present or functional.  You can view the documentation for each revision of the language using the sidebar and match it to the version of FrameFX your implementation of Void2D uses (see the comments at the top of the file to know what version you have).

# Using FrameFX

To use FrameFX in your game, you will need to load its compiled FrameFX shader (.v2s) into memory at startup.  This is done by calling `FrameFX.registerShader` and passing the path to the compiled shader, as well as a string you want to use as an unique identifier.  Then during the game loop when you wish to enable FrameFX, call `FrameFX.setShader` and pass it the string of the unique identifier of the desired shader.  To disable FrameFX, you can call the method with an empty string.  Note that the shader will stay enabled until it is either turned off or another shader replaces it.

# Writing FrameFX Shaders

It is strongly recommended that developers have at least a basic understanding of assembly language programming before  they attempt to write FrameFX shaders.  For those without the knowledge, the SNES and Genesis are great places to start.

Download [TranslationMagic](https://github.com/Kirby0Louise/TranslationMagic), open it and create a new shader.  From there you can use the reference guide below to code your desired shader.  When you are finished, save your work and then compile it.  Move the compiled .v2s file to where you want it.

# FrameFX Registers, Flags and Misc v1.0

#### Address Registers - A0, A1, A2, A3, A4, A5, A6, A7
#### Data Registers - D0, D1, D2, D3. D4, D5. D6, D7
#### Flags - N/A, N/A, N/A, N/A, Zero (Z), Negative (N), Carry (C), Overflow (V); Program Counter (PC)
#### Address Space Layout
* 0x0000000 - 0x07FFFFF:  Work RAM
* 0x0800000 - 0x0FFFFFF:  Program RAM (your compiled shader gets loaded here)

# FrameFX Opcode Table v1.0

### Math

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

### Bit Manipulation

Mnemonic | Hex | Length | Syntax | Details
--- | --- | --- | --- | ---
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

### Branching and Program Flow Control

Mnemonic | Hex | Length | Syntax | Details
--- | --- | --- | --- | ---
JMP | $23 | 5 | JMP address | Unconditional jump by signed offset at the address specified
JMPI | $24 | 5 | JMPI offset | Unconditional jump by signed offset
JSR | $25 | 5 | JSR address | Unconditional subroutine jump by signed offset at the address specified
JSRI | $26 | 5 | JSRI offset | Unconditional subroutine jump by signed offset
BRAZ | $27 | 5 | BRAZ address | Branch to subroutine at PC + signed offset at the address specified if Zero flag is set
BRAZI | $28 | 5 | BRAZI offset | Branch to subroutine at PC + signed offset specified if Zero flag is set
BRAN | $29 | 5 | BRAN address | Branch to subroutine at PC + signed offset at the address specified if Negative flag is set
BRANI | $2A | 5 | BRANI offset | Branch to subroutine at PC + signed offset specified if Negative flag is set
BRAC | $2B | 5 | BRAC address | Branch to subroutine at PC + signed offset at the address specified if Carry flag is set
BRACI | $2C | 5 | BRACI offset | Branch to subroutine at PC + signed offset specified if Carry flag is set
BRAV | $2D | 5 | BRAV address | Branch to subroutine at PC + signed offset at the address specified if Overflow flag is set
BRAVI | $2E | 5 | BRAVI offset | Branch to subroutine at PC + signed offset specified if Overflow flag is set
RTS | $2F | 1 | RTS | Returns from the current subroutine

### Reading and Writing to Frame Buffer

Mnemonic | Hex | Length | Syntax | Details
--- | --- | --- | --- | ---
GETPIX | $30 | 6 | GETPIX address, register | Gets the RGBA value of a pixel from the frame buffer using coordinates at the address specified and stores it in the register specified.  The first two bytes of the address specify the X coordinate, the second two bytes specify the Y coordinate
GETPIXI | $31 | 6 | GETPIXI value, register | Gets the RGBA value of a pixel from the frame buffer using coordinates specified and stores it in the register specified.  The first two bytes of the address specify the X coordinate, the second two bytes specify the Y coordinate
GETPIXR | $32 | 3 | GETPIXR register, register | Gets the RGBA value of a pixel from the frame buffer register specified and stores it in the register specified.  The first two bytes of the address specify the X coordinate, the second two bytes specify the Y coordinate
SETPIX | $33 | 9 | SETPIX address, address | Sets the RGBA value of a pixel to the frame buffer using coordinates at the address specified using the data at address specified.  The first two bytes of the address specify the X coordinate, the second two bytes specify the Y coordinate
SETPIXI | $34 | 9 | SETPIXI address, value | Sets the RGBA value of a pixel to the frame buffer using coordinates at the address specified using the data specified.  The first two bytes of the address specify the X coordinate, the second two bytes specify the Y coordinate
SETPIXR | $35 | 6 | SETPIXR address, register | Sets the RGBA value of a pixel to the frame buffer using coordinates at the address specified using the register specified.  The first two bytes of the address specify the X coordinate, the second two bytes specify the Y coordinate
SETPIXIA | $36 | 9 | SETPIXIA value, address | Sets the RGBA value of a pixel to the frame buffer using coordinates specified using the data at address specified.  The first two bytes of the data specify the X coordinate, the second two bytes specify the Y coordinate
SETPIXII | $37 | 9 | SETPIXII value, value | Sets the RGBA value of a pixel to the frame buffer using coordinates specified using the data specified.  The first two bytes of the data specify the X coordinate, the second two bytes specify the Y coordinate
SETPIXIR | $38 | 6 | SETPIXIR value, register | Sets the RGBA value of a pixel to the frame buffer using coordinates specified using the register specified.  The first two bytes of the data specify the X coordinate, the second two bytes specify the Y coordinate
SETPIXRA | $39 | 6 | SETPIXRA register, address | Sets the RGBA value of a pixel to the frame buffer using the register specified and the data at the address specified.  The first two bytes of the register specify the X coordinate, the second two bytes specify the Y coordinate
SETPIXRI | $3A | 6 | SETPIXRI register, value | Sets the RGBA value of a pixel to the frame buffer using the register specified and the data specified.  The first two bytes of the register specify the X coordinate, the second two bytes specify the Y coordinate
SETPIXRR | $3B | 3 | SETPIXRR register, register | Sets the RGBA value of a pixel to the frame buffer using the register specified and register specified.  The first two bytes of the register specify the X coordinate, the second two bytes specify the Y coordinate