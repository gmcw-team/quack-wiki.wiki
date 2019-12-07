Quack keeps its internal state inside a ds_map. The normal contents of this ds_map are listed below. Adapters can insert other keys into the ds_map to store parsing state.

# state[? "story"]
The current story being parsed. Typically this does not change during the lifetime of the state.

# state[? "stories"]
This contains all stories passed to it by `quack_state_new()`, it is possible to access other passages inside here via:
```
var story = state[? "story"]
var passages = story[? "passages"]
var target_passage = passages[? <name of passage>]
```

# state[? "callstack"]
This contains the call stack used internally by quack

# state[? "adapter"]
This contains the adapter that will be used by quack

# state[? "passage"]
This is the name of the passage that will be parsed next time `quack_start_conversation()` is called. This can be set directly, or set using `quack_state_set_passage()`.

# state[? "active"]
Reserved for future use