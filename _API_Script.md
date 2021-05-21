# Script API

## Script.properties(props)

Defines some metadata about your script. This is the only mandatory call to produce a working script.

Example:

```lua
Script.properties({
  name = 'Slowdown Fix',
  description = 'Removes the slowdown during effects',
  author = 'Archaemic',
  version = '1.0.0'
})
```

## Script.opt_bool(key, help_string, default_value = false)

Declare and fetch a boolean option.  
Returns the value of the option.  

This will be reflected as a checkbox in the application.  
`key` can be any string as long as it is unique within a script.  
The default value of the option is controlled by `default_value`, which itself defaults to false.

Example:
```lua
local foo = Script.opt_bool("foo", "Use foo", true)
```
