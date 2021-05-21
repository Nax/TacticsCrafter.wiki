# Symbols API

Symbols are addresses that are given names.  
The [[ASM|_API_ASM]] API can resolve symbols automatically.

## Symbols[name]

Returns the address of a given symbol, of `nil` if no such symbol exists.  

Example:
```lua
local addr = Symbols["FooBar"]
```

## Symbols[name] = addr

Creates a new symbol, or replace its address if one already exists.  
Very useful when used together with `ASM.new`.

Example:
```lua
Symbols["FooBar"] = ASM.new([[
  jr ra
  nop
]])

-- In another script

ASM.patch(0x08901234, "j FooBar")
```
