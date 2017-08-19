Some kind of primitive introspection is provided in this library, __but only on talent-level__ (to not violate any kind of
encapsulation on object-level). It also provides some sort of reflection upon objects, querying and "extracting" (without
the loss) the current applied talent, only if such object is actually an object provided by this library. The introspection
functions for talents are:

```lua
talents.requires  (talent1, selector1) --> boolean
talents.provides  (talent2, selector2) --> boolean
talents.conflicts (talent3, selector3) --> boolean
```

While, the talent query over the object (here, called _talent abstraction_) is called as:

```lua
local talent = talents.abstract (result)
```

Where:

```lua
-- assume again that 'talents' contains the reference to our major module --

local result  = talents.decorate (talent1, object)
local talent2 = talents.abstract (result)

assert (rawequal (talent1, talent2))
```

Holds for all talent1 existing in the set of talents, and also for all object existing in the set of Lua's objects.

