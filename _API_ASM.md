# ASM API

This API exposes a fully functional MIPS assembler.

## ASM.patch(addr, asm)

Assemble the given source assembly at the target address.

Example:
```lua
ASM.patch(0x08901234, [[
  li a0, 0x12345678
  j sceIoOpen
]])
```

## ASM.new(asm)

Allocates a buffer big enough to contain the given assembled code and assemble it there.  
Returns the allocated address.  

Example:
```lua
local addr = ASM.new([[
  jr ra
  li v0, 0
]])

ASM.patch(0x08901234, "j " .. addr)
```
