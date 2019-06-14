## How to use this library ?

You just need to `require` the `color.lua` like this :

```lua
Color = require 'color'
```

Then, you will be able to use the `color` library.

## How does this work ?

Once, the library has been imported, you could use it by creating a Color, like this (change the `r`, `g`, `b` and (optional) `a`) :

```lua
local yourColor = Color( r, g, b, a )
```

Then you should use some functions on it.

## Which functions can we use ? (metamethods)

On your created color, you could use the following functions :

```lua
--  > Functions which return values
yourColor:GetRed() --> return the red value
yourColor:GetGreen() --> return the green value
yourColor:GetBlue() --> return the blue value
yourColor:GetAlpha() --> return the alpha value
yourColor:GetSum( plusAlpha ) --> return the sum of each color value, if 'plusAlpha' then add alpha value to the sum
yourColor:Expose() --> return the four values: red; green; blue; alpha

--  > Functions which modify
yourColor:SetRed( r ) --> change the red value
yourColor:SetGreen( g ) --> change the green value
yourColor:SetBlue( b ) --> change the blue value
yourColor:SetAlpha( a ) --> change the alpha value
```