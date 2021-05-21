# Memory API

## Memory.alloc(size)

Allocates a new buffer inside (E)BOOT.BIN and return its address.  
The allocation is always word-aligned and thus suitable for machine code or any load/store instruction.

Example:
```lua
local addr = Memory.alloc(256)
```
