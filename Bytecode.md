The bytecode for GameMaker: Studio is formatted in 32-bit blocks. The first byte of each instruction is an opcode and following bytes are instruction specific. Some instructions span more than a single 32-bit block.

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

## 0xc0: push

The push instruction is followed by a byte which indicates the kind of push. The kinds are as follows;

Byte | Symbol | Kind
-----|--------|-----
0x00 | d | 8-byte (64-bit) double
0x02 | i | 4-byte (32-bit) integer
0x05 | v | variable
0x0f | e | 2-byte (16-bit) word
