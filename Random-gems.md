Some random gems found while disassembling code


## Initialize registers to 0 in 8 bytes:

```
0000011C  B90B00            mov cx,0x8
0000011F  6A00              push byte +0x0   ; writes word to stack
00000121  E2FC              loop 0x11f
00000123  61                popa             ; pops 8 general purpose registers from stack
```