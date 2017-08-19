To plug directly this library, you can use the `'talents.pluggable'` module. This module always returns a function,
which acts like a ML Functor providing inversion of control and dependency injection. This "functor" will take a
certain structure and yield a fresh/instantiated `talents` module. In such structure, some properties can be defined
(they're optional, not required, though):

```lua
local functor = require 'talents.pluggable'

-- assume by now that the following values are blindly bound --
local configuration = {
   identity = identity,
   equality = equality,
   iterator = iterator,
   inspect  = inspect,
}

local talents = functor (configuration)
```

---

__NOTE__: You should try to subsume how many default configurations you can in your configuration functions. The
default configurations can be found in the module `'talents.internals.default'`, just require it and select the
appropriate configuration property.

---


The `identity` function is used to provide proxies assuming the target object identity. To do that, you just map
references to references here, if a reference maps to itself, it will use its own identity (which is the default
configuration if `identity` is not provided). This configuration is needed to _read from_ and _write to_ Lua tables, which
are by default based on the `rawequal` identity discrimination. So, all of the pluggable module external reads and writes pass
through the `identity` function, a custom one will provide you the capability to define your own operators for these talents,
for instance.

The `equality` is a function to compare values. The default configuration stands for the `rawequal`, discriminating
the identity. It's used internally, for example, to compare if a slot value is either a requirement or an arising conflict.

For type introspection, use `inspect`. You can plug your own type introspection capability, for example, performing
class introspection of class-based objects. By default, it will be bound implicitly to the `type` function. By now,
this configuration is pretty useless, but it is parametrized anyways due the future support for contracts on talent
requirements.

Another configuration here is the `iterator`, which is by default `pairs`. It is used to perform shallow cloning in
this library, you can anyways plug your own definition and iterate private/protected fields, or even restrict the
iteration for some sort of subjective/contextual fields. As said previously on the introduction, it is also possible
to provide an iterator which performs deep cloning.

