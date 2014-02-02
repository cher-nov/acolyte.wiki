The GameMaker: Studio virtual machine interprets bytecode which represents the user defined portion of game logic. This page is dedicated to formally documenting the exact format of this bytecode.

## VM Types

Most instructions will encode one or more types for their operation. The following table shows all the types GM:S will correctly decode from instructions and their corresponding byte representation.

Byte | Internal | Symbol | Type
-----|----------|--------|-----
0x00 | eVMT_Double | d | 64-bit double
0x01 | eVMT_Float | f | 32-bit float
0x02 | eVMT_Int | i | 32-bit signed integer
0x03 | eVMT_Long | l | 64-bit signed long
0x04 | eVMT_Bool | b | bool
0x05 | eVMT_Variable | v | variable reference
0x06 | eVMT_String | s | string
0x07 | eVMT_Instance | n/a | instance
0x0f | eVMT_Error | e | 16-bit signed integer

## Instructions

Instructions for GameMaker: Studio are formatted in 32-bit blocks. The first byte of each instruction is an opcode and following bytes are instruction specific. Some instructions span more than a single 32-bit block.

To decipher an opcode using the following table, lookup the byte nibbles horizontally and then vertically.

0x | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | a | b | c | d | e | f
---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---
**0** | | | | | | | | | | | | | [push](#wiki-0xc0-push) | | | |
**1** | | | | | | | | | | | | | | | | |
**2** | | | | | | | | | | | | | | | | |
**3** | | | | | | | | | | | | | | | | |
**4** | | | | | | | | | | | | | | | | |
**5** | | | | | | | | | | | | | | | | |
**6** | | | | | | | | | | | | | | | | |
**7** | | | | | | | | | | | | | | | | |
**8** | | | | | | | | | | | | | | | | |
**9** | | | | | | | | | | | | | | | | |
**a** | | | | | | | | | | | | | | | | |
**b** | | | | | | | | | | | | | | | | |
**c** | | | | | | | | | | | | | | | | |
**d** | | | | | | | | | | | | | | | | |
**e** | | | | | | | | | | | | | | | | |
**f** | | | | | | | | | | | | | | | | |

### 0xc0: push

The push instruction moves a value onto the stack. The next byte indicates the kind of push as a VM Type.

#### push.d
