# Script API

## Script.properties(props)

Defines some metadata about your script. This is the only mandatory call to produce a working script.

Example:

```
Script.properties({
  name = 'Slowdown Fix',
  description = 'Removes the slowdown during effects',
  author = 'Archaemic',
  version = '1.0.0'
})
```