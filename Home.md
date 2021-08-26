# Welcome to the PityBoy wiki!

Feel to free expanding this wiki!

## Key Definiotions
```
X (In Code 0) - A Button
Z (In Code 1) - B Button
Q (In Code 6) - Select Button
E (In Code 7) - Start Button
```

## D-Pad Definitions

```
Arrows to control the D-Pad,
UP (In code 2)
DOWN (In code 3)
LEFT (In code 4)
RIGHT (In code 5)
```

### Project folder structure:
`project.info` Contains information about project and will be mainly used for upcoming website  
`code.lua` Not created by default. Entire script is called once on launch and every frame (60 per second) function `code()` is called  
`sprites.pit` Sprites file, First 6 bytes is header and version  
`map0-3.pit` Maps, First 6 bytes is header and version  

### Example Program,
This is an example of a program that displays `Hello World!` in the log console
```lua
function code()
    log('Hello World!')
end
```