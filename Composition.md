Composition here means the symmetric sum operator known in the Traits model. This operation allows us to
decouple and combine multiple pieces of "abstract" objects. So, in some sense, this thing is a great helping
hand during the refactoring process. Nevertheless, it is possible to use it in the early process of development
as well (giving rise to much reuse and maintainability). This composition operator doesn't work only on behaviors,
but also for states. In the case, states are seen as "default" values (it's not possible to mutate the talent itself
'cause it is abstract and we must protect that against unwanted or accidental changes). Composition, so, takes two
talents and merges their associated definitions, possibly with conflicts.

For a better view of composition, the following table can help you to understand that (notice that row and column
headers are the elements being symmetrically composed, the cell between such rows and columns is the result of
such composition):

|          |  value1  |  value2  | required | conflict |
|:--------:|:--------:|:--------:|:--------:|:--------:|
|  value1  |  value1  | conflict |  value1  | conflict |
|  value2  | conflict |  value2  |  value2  | conflict |
| required |  value1  |  value2  | required | conflict |
| conflict | conflict | conflict | conflict | conflict |

Where value1 and value2 are distinct values. As you can see, it's really easy to produce conflicts, so a proper care
should be used when composing talents. To ignore conflicts, you can anyways resort to talent inheritance, but it is
strongly advised to use contextual activation (where talents are seen as contextual layers from the Context-Oriented
paradigm). To compose talents, we will often say:

```lua
local talent3 = talents.compose (talent1, talent2)
```

But a syntax sugar is provided as well:

```lua
local talent3 = talent1 + talent2
```

During talent application and talent activation, detected conflicts are raised under the standard below:

```lua
local reason = require ('talents.internals.reason').conflict (selector)

error (reason)
```

Where `selector` is the field which the system have detected an arising conflict.

