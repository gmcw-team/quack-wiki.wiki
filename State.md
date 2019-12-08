Quack keeps its internal state inside a ds_map. The normal contents of this ds_map are listed below. Adapters can insert other keys into the ds_map to store parsing state.

# state[? "story"]
The current story being parsed. This is a string that corresponds to one of the stories in the game. This matches the string name of the story created in the editor. Typically, each `state` should not change the story during its lifetime.

# state[? "stories"]
This is a ds_map of all stories within a game file. It is possible to drill down to individual passages:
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