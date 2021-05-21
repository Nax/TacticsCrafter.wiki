# Patch API

This API exposes a set of low-level primitives to patch the game on a binary level.  
Every time one of these functions takes an address, it's a runtime address (0x08804000 onwards).

## Patch.write8(addr, value)

Write a byte to the given address.

Example:
```lua
Patch.write8(0x08901234, 0xdd)
```

## Patch.write16(addr, value)

Write a half to the given address.  
Does not need to be aligned.

Example:
```lua
Patch.write16(0x08901234, 0xccdd)
```

## Patch.write32(addr, value)

Write a word to the given address.  
Does not need to be aligned.

Example:
```lua
Patch.write32(0x08901234, 0xaabbccdd)
```

## Patch.cstring(addr, value)

Write a NUL-terminated string to the given address.  
The string will be encoded as-is. As such, this should only be used to write strings consumed by PSP APIs.

Example:
```lua
Patch.cstring(0x08901234, "disc0:/PSP_GAME/SYSDIR/BOOT.BIN")
```

## Patch.string(addr, value)

Write a **non-terminated** string to the given address.  
Rarely useful. Can occasionaly be used to partially replace an existing string.

Example:
```lua
Patch.string(0x08901234, "disc1")
```
