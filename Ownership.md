There is a really simple Ownership System in this library. It employs _owners-as-modifiers_ discipline, meaning
that the given object is only "modified" inside the respective owner's scope. Every time we decorate a target
object, the result one will be internally attached with a owner reference. This owner reference is bound to the
current thread reference calling `talents.decorate`, and any sender running inside this thread can indeed perform
mutations on that owned receiver. Senders running inside other threads are only able to read from the owned object,
even if these senders are the same which previously have accessed this owned object inside the owner thread.

Although Lua's threads (often known as coroutines) are green threads (so no parallelism is used internally),
computations are still prone to the "interleaving of mutations" (that is, race conditions). This is the why
of restricting mutations to only one thread. Note that this prevents data races, but not non-synchronized
updates. For that, you must explicitly use some kind of Observer/Listener design pattern, or even Reactive
Programming if needed.

Talent (contextual) activation has some subtle things here. First, 'cause an internal decorated object is dependent
over the identity of the talent and the identity of the target object, this library won't generate fresh objects
depending on the current/running thread. Secondly, 'cause this decorated object is lazily computed, it will force
the evaluation of the "thunk" in the current thread scope, and then, bind it as owner. You should pay much attention
in your code, mostly where `talents.activate` is initially called -- calling it twice with the same inputs, on different
coroutines and with no known evaluation order (dependent on random numbers, for instance) can lead to unexpected
things (they are yet trapped errors, assuming that the provided test suite covers sufficient cases).

On any attempt to mutate an object outside its owner thread, the following exception is raised:

```lua
-- assume that `selector` and `value` are bound to the values used on mutation, e,g: --
--   object[ selector ] = value                                                      --

local reason = require ('talents.internals.reason').ownership (selector, value)

error (reason)
```

