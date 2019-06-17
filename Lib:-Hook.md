## How to use this library ?

You just need to `require` the `hook.lua` like this :

```lua
Hook = require 'hook'
```

Then, you will be able to use the `hook` library.

## How does this work ?

Once, the library has been imported, you could use the given functions :

## Which functions can we use ?

```lua
Hook.Add( eventName, id, func ) --> add a hook to a 'eventName' and with a specified 'id', once this hook is called, it will call the 'func' function 
Hook.Remove( eventName, id ) --> remove the hook with the specified 'eventName' and 'id'
Hook.Call( eventName, id, ... ) --> call all (or the hook, if 'id' is given) the hooks with the specified 'eventName' and, if given, the 'id'. It will call the functions with the args '...'.
Hook.SetDebug( state ) --> set this to 'false' to desactivate print
```
## Can you give some exemples ?

Yes :

```lua
Hook = require( "hook" ) --> import the library

Hook.Add( "Testing", "Blabla", function( ... ) -- adding a hook with a given 'eventName' and 'id'
    print( ... )
end )
Hook.Add( "Testing", "Blabla2", function()
    print( "I'm getting called" )
end ) 
Hook.Call( "Testing", nil, "Hey,", "how", "are", "you", "?" ) --> call all hooks with "Testing" in their 'eventName' and give it some args
Hook.Call( "Testing", "Blabla2" ) --> call the hook with event name: "Testing" and id: "Blabla2" and give any args

-- > Outputs:
-- Add hook with event 'Testing' and id 'Blabla'
-- Add hook with event 'Testing' and id 'Blabla2'
-- Call hooks with event 'Testing'
-- Hey,	how	are	you	?
-- I'm getting called
-- I'm getting called
-- Call hook with event 'Testing' and id 'Blabla2'
```