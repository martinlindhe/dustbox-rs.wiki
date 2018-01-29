Some random gems found while disassembling code


## Initialize registers to 0 in 8 bytes:

```
zero_regs:
B90B00            mov cx,0x8
6A00              push byte +0x0   ; writes word to stack
E2FC              loop zero_regs
61                popa             ; pops 8 general purpose registers from stack
```