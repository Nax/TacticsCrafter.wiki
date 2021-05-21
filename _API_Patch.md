# Patch API

This API exposes a set of low-level primitives to patch the game on a binary level.  
Every time one of these functions takes an address, it's a runtime address (0x08804000 onwards).

## write8(addr, value)

Write a byte to the given address.

Example:
```
Patch.write8(0x08901234, 0xdd)
```

## write16(addr, value)

Write a half to the given address.  
Does not need to be aligned.

Example:
```
Patch.write16(0x08901234, 0xccdd)
```

## write32(addr, value)

Write a word to the given address.  
Does not need to be aligned.

Example:
```
Patch.write32(0x08901234, 0xaabbccdd)
```

## cstring(addr, value)

Write a NUL-terminated string to the given address.  
The string will be encoded as-is. As such, this should only be used to write strings consumed by PSP APIs.

Example:
```
Patch.cstring(0x08901234, "disc0:/PSP_GAME/SYSDIR/BOOT.BIN")
```

## string(addr, value)

Write a **non-terminated** string to the given address.  
Rarely useful. Can occasionaly be used to partially replace an existing string.

Example:
```
Patch.string(0x08901234, "disc1")
```
