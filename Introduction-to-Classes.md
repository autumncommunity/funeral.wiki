Lua is a good language, but he haven't a lot of cool things.\
For example - easy class creation.\
That's why we tried to implement simple class system in Lua.\
**Yes**, it based on metatables.\
This system is abstraction over metatables.\
But let me better tell you how to work with it.

# How to create yourown class.
Funeral is loading all lua files, that places in **lua/classes/client**, **lua/classes/shared** and **lua/classes/server** folder.
So, first that you need to do - create **.lua** file in **lua/classes/(state: client, shared, server)**.

For example we will be create "Human" class in **lua/classes/shared/human.lua**
Paste this code (base of class):
```lua
local class = {}
class.name = "Human" -- Name of class' table in lua global table

function class:new(name)
  self.name = name
end

return class
```

So, now we have function **Human:new(name)** in lua global table.
This system is familar to panel's define in Garry's Mod.

```lua
local new_human = Human:new("John")
print(new_human) -- output: [object Human]
```

And we can get class metatable.
```lua
print(new_human:GetClass()) -- output: [class Human]
```

It's awesome, right?